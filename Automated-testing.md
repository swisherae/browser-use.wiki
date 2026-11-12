## Part 1: Find The Gaps

### What I ran

browser-use ships **no coverage tooling at all**. There is no `pytest-cov` or `coverage` entry in
`pyproject.toml`, and the CI workflow (`.github/workflows/test.yaml`) runs pytest file by file in a
matrix without measuring coverage. So the first step was adding it:

```
python -m ensurepip --upgrade
python -m pip install "coverage[toml]" pytest-cov
python -m pytest tests/ci -o addopts="" --cov=browser_use --cov-report=term --cov-report=xml:docs/coverage-before.xml
```

The `-o addopts=""` matters. The project's own pytest configuration sets
`addopts = "-svx --strict-markers --tb=short --dist=loadscope"`, and the `-x` in there stops the run
at the first failure. My first attempt looked like a complete run and was not: it halted after 88
tests. Overriding `addopts` was the difference between a number and a fiction.

**Report committed to:** `docs/coverage-before.xml`

### The numbers

- **Line coverage: __%** (coverage.py measures statement coverage by default; this is lines
  executed, not branches)
- Tests: __ passed, __ failed, __ skipped

### Do I believe the number?

Only as a rough floor, for three reasons.

**It is line coverage, not branch coverage.** A line counts as covered the moment it executes.
`ClickableElementDetector.is_interactive` is a chain of about fifteen early returns; a single test
walking through it marks most of the function covered while exercising one path out of many.

**Parts of this suite cannot run on my machine.** Many tests launch real Chrome instances or reach
the network, so failures and skips here are environmental rather than evidence about the code. The
number measures what ran on a Windows laptop, not what the project's CI measures.

**Coverage says nothing about assertions.** The example from the brief is the point: a test can call
a function, assert nothing, and still mark every line covered. I found that pattern in this
project's own suite, in the file I was about to add tests to.

So I treated coverage as a map of *where nobody has looked*, not as a quality score, and picked my
three characterization targets from the modules the report showed at or near zero.
## Part 2: Characterize What Exists

**Commit:** `57aaceff` — `A7-Tests: Characterize clickable element detection, watchdog wiring and snapshot parsing`
**54 tests, all passing.** No production code was changed to make any of them reachable.

I picked by asking what the agent cannot work without: what it may **click**, how its components
get **wired together**, and what it **sees**. All three had zero tests.

### 1. `ClickableElementDetector.is_interactive` — what the agent may click

`browser_use/dom/serializer/clickable_elements.py`, 246 lines, 27 tests.
Every click and keystroke depends on this returning True for the right elements.

- **Normal:** `<button>` is interactive, a plain `<div>` is not, every `<a>` counts even without `href`.
- **Boundary:** an iframe must be **strictly larger** than 100x100, so exactly 100x100 is not
  interactive. The icon band is 10 to 50 inclusive, so a 51px icon falls out of it. A label finds a
  wrapped input two levels deep but **not** three, because the descendant search stops at depth two.
- **Failure path:** text nodes exit before any heuristic runs; `<html>` and `<body>` are always
  excluded.

Two behaviours surprised me enough to name them in the tests:

```python
def test_isInteractive_whenAxDisabled_returnsFalseEvenForButton(self):
    node = make_node('button', ax_properties=[EnhancedAXProperty(name='disabled', value=True)])
    assert ClickableElementDetector.is_interactive(node) is False

def test_isInteractive_whenAxCheckedPropertyPresentButFalse_returnsTrue(self):
    """Surprising but current: presence of 'checked' counts, its value is not read."""
    node = make_node('div', ax_properties=[EnhancedAXProperty(name='checked', value=False)])
    assert ClickableElementDetector.is_interactive(node) is True
```

The accessibility check runs *before* the tag check, so a disabled button is not clickable, while a
div merely carrying `aria-checked="false"` is.

### 2. `BaseWatchdog.attach_handler_to_session` — how components get wired

`browser_use/browser/watchdog_base.py`, 321 lines, 7 tests.
Every watchdog in the project reaches the event bus through this one static method.

- **Normal:** a correctly named handler registers without error.
- **Boundary:** the circuit breaker skips handlers while CDP is disconnected, but **lifecycle events
  are exempt**, so `BrowserErrorEvent` still runs on a dead connection and `PlainTestEvent` does not.
- **Failure path:** the naming convention is enforced by assertions, so `handle_PlainTestEvent`,
  `on_SomethingElse` and a callable object with no `__name__` are all rejected.

These use a real `BrowserSession` that is never started, which is exactly the disconnected state the
circuit breaker guards, so no mocking was needed. One test documents a sharp edge: after a handler
is skipped, asking for results raises `ValueError: Expected at least one handler to return a
non-None result` rather than returning an empty list. The skip is silent at dispatch and loud at the
result.

### 3. `_is_sensitive_input` and friends — what the agent sees

`browser_use/dom/enhanced_snapshot.py`, 219 lines, 20 tests.
This decides whether an input's live value is withheld so it cannot reach logs or the model, which
connects directly to the secret-leak work in the security assignment.

- **Normal:** `type=password`, `type=file`, `type=hidden`, `autocomplete=cc-number` and
  `autocomplete=one-time-code` are sensitive; `type=text` and `autocomplete=email` are not.
- **Boundary:** an out-of-range snapshot index returns False; every name/value pair in a row is
  examined, not just the first; attribute names and values are lowercased, so markup casing
  does not matter.
- **Failure path:** a corrupt string index is skipped rather than raising `IndexError`, and an
  unpaired trailing attribute name is dropped by the pairwise walk.

## Part 3: Red, Green, Refactor On A Real Defect

### The defect

`allowed_domains` accepts host globs. A pattern like `*google.com` is passed straight to
`fnmatch` against the hostname in `SecurityWatchdog._is_url_match`
(`browser_use/browser/watchdogs/security_watchdog.py:252`), so it matches any host whose name
*ends with those letters*, including `evilgoogle.com`. An attacker only has to register a domain
ending in the allowed string.

This is reported upstream in **PR #6070**, open since 2026-10-15, rated high with CWE-155:
`https://github.com/browser-use/browser-use/pull/6070`

I reproduced it before writing anything:

```
True   https://www.google.com/
True   https://google.com/
True   https://evilgoogle.com/      <- bypass
True   https://nonegoogle.com/x?a=1 <- bypass
False  https://google.com.attacker.net/
```

Note the last line: prefixing the allowed name is already blocked. Only the suffix case is wrong.

### Red

**Commit:** `4a246808` — `A7-Red: Failing test for allowed_domains glob matching across domain boundary`
**File:** `tests/ci/security/test_domain_glob_boundary.py`

The test asserts both halves, so a fix cannot pass by simply refusing the pattern:

```python
@pytest.mark.parametrize('url', ['https://google.com/', 'https://www.google.com/', 'https://mail.google.com/inbox'])
def test_isUrlAllowed_whenHostIsTheDomainOrASubdomain_returnsTrue(self, url):
    assert watchdog_allowing('*google.com')._is_url_allowed(url) is True

### Green

**Commit:** `06bf61b1` — `A7-Green: Fix allowed_domains host glob matching across domain boundary`
**Change:** 8 lines added to `browser_use/browser/watchdogs/security_watchdog.py`, nothing removed.

The existing code had three glob branches: `*.example.com` anchored at a domain boundary,
`something/*` matched against the whole URL, and everything else handed to `fnmatch`. A host glob
like `*google.com` fell into that last branch, which is why it matched any name ending in those
letters. The fix gives it its own branch, reusing the boundary rule the `*.` form already used:

```python
elif pattern.startswith('*') and len(pattern) > 1 and '://' not in pattern:
    # Host glob like *google.com. Anchor it at a domain boundary, otherwise fnmatch
    # also matches evilgoogle.com, which is a different registrable domain.
    domain_part = pattern[1:]
    if host == domain_part or host.endswith('.' + domain_part):
        # Only match http/https URLs for domain-only patterns
        if scheme in ['http', 'https']:
            return True
```

Three conditions keep the change small and contained:

- `pattern.startswith('*')` — a star in the middle, like `goo*le.com`, keeps its old `fnmatch`
  behaviour. I had this wrong on the first attempt and the condition caught patterns it shouldn't.
- `len(pattern) > 1` — the bare `*` pattern means "allow everything" and is used by existing tests,
  so it still falls through to `fnmatch`.
- `'://' not in pattern` — full-URL patterns such as `https://*.example.com` are untouched.

**Result:**

```
tests/ci/security/test_domain_glob_boundary.py ......  8 passed in 3.94s

tests/ci/security + all three characterization files
161 passed in 33.68s
```

The three red failures are gone, and nothing else in the security suite moved. One file,
`tests/ci/security/test_mcp_allowed_domains.py`, is excluded from that run: it errors during setup
with `AttributeError: 'Server' object has no attribute 'add_request_handler'`, which is a version
mismatch in the installed `mcp` package and fails identically on a clean checkout.

### Refactor

**Commit:** `67b3e09d` — `A7-Refactor: Clean up SecurityWatchdog glob matching`
**Change:** 19 lines added, 12 removed, in `security_watchdog.py`. **No test file was touched**, and
the same 161 tests pass.

A refactor was warranted, and my own Green commit is what created the need. Fixing the bug left the
domain-boundary rule written out twice in `_is_url_match`, once for `*.google.com` and once for
`*google.com`:

```python
domain_part = pattern[2:]
if host == domain_part or host.endswith('.' + domain_part):
    if scheme in ['http', 'https']:
        return True
```

That is the same mistake in miniature that produced this bug class in the first place: one rule
expressed in more than one place, so the places drift. I extracted it:

```python
@staticmethod
def _host_is_within_domain(host: str, domain: str, scheme: str) -> bool:
    """True when host is `domain` itself or a subdomain of it, for http/https only.

    Single definition of the domain-boundary rule, so every glob form in _is_url_match
    anchors identically. Matching a bare suffix is what let `*google.com` accept
    `evilgoogle.com`.
    """
    if host != domain and not host.endswith('.' + domain):
        return False
    # Only match http/https URLs for domain-only patterns
    return scheme in ['http', 'https']
```

Both glob branches now call it, so `_is_url_match` reads as a list of pattern *shapes*, with the
boundary rule stated once. A future glob form, and the history here says there will be one, gets the
anchoring for free instead of re-deriving it.

**What I deliberately did not do.** The deeper fix is the one named in my security threat model:
stop re-implementing the browser's host parsing in Python and decide at the point the request is
made. That is a redesign, not a refactor, and it would change behaviour, so it does not belong in a
commit whose contract is that the tests stay untouched.

## Part 4: What The Code Told You

### What fought me

**1. The event bus made the asynchronous parts easy, and the constructor made them hard.**
`BaseWatchdog.attach_handler_to_session` turned out to be testable without a browser, because a
`BrowserSession` can be constructed and never started, which is exactly the disconnected state the
circuit breaker guards. That is low coupling working: the watchdog talks to the session through an
event bus, so I could observe behaviour by dispatching events rather than by driving Chrome.

The opposite was true of the session itself. `BrowserSession.__init__` registers eight event
handlers (`session.py:716-724`), so merely constructing one wires it into a bus. My first test file
hung for ten minutes because the fixture never tore that down. The fix was to adopt the teardown the
rest of the suite uses, `await session.kill()`, which I found by reading other tests rather than
from any API documentation.

- **Principle violated:** constructors should not do real work. Wiring is work, and it is work with
  a lifetime.
- **What I would introduce:** an explicit `attach()` step separate from construction, so a session
  object can exist without subscribing to anything. The watchdogs already work this way via
  `attach_to_session()`; the session does not follow its own pattern.

**2. Detection logic is reachable, but only because it is accidentally pure.**
`ClickableElementDetector.is_interactive` takes a node and returns a bool, so 27 tests needed no
browser at all. Nothing in the design *guarantees* that, though: it reads
`node.snapshot_node.bounds`, `node.ax_node.properties` and `node.attributes`, so it depends on the
shape of three nested CDP-derived structures. My test factory had to construct all of them to vary
one field.

- **Principle:** Low Coupling, partially honoured. The function does not depend on the browser, but
  it does depend on the full shape of the snapshot model.
- **What I would introduce:** a small value type for "the things that decide interactivity" (tag,
  role, attributes, bounds, cursor), built once by the snapshot layer. The detector would then
  depend on five fields rather than on three object graphs.
