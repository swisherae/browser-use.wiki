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

## Part 5: Write It Up

### What testing this code told me about how the project is built

The project is built around an event bus, and that choice showed up directly in how testable things
were. Anything that communicates by dispatching events was reachable without a browser: I tested the
watchdog circuit breaker using a real `BrowserSession` that was never started, because "not started"
is exactly the disconnected state it guards. Anything that communicates by holding an object was
harder. `BrowserSession.__init__` wires eight handlers onto the bus (`session.py:716-724`), so
constructing one has a lifetime and a teardown, and my first test file hung for ten minutes until I
copied `await session.kill()` from another test.

The second thing it told me is that this codebase stores its rules as long chains of conditions
rather than as named concepts. `is_interactive` is fifteen early returns whose *order* is the
specification: the accessibility check runs before the tag check, so a disabled button is not
clickable. No name says that. The only way to learn it was to write a test and watch which branch
won.

### The defect, how I found it, and the smallest fix

`allowed_domains` accepts host globs, and a pattern like `*google.com` was handed to `fnmatch`
against the hostname, so it also matched `evilgoogle.com`. I did not find it by reading: I found it
in the issue tracker, in open PR #6070 filed 2026-10-15, and then reproduced it in five lines
against a real `SecurityWatchdog`.

The smallest fix was eight lines: give that pattern shape its own branch and anchor it at a domain
boundary, reusing the rule `*.google.com` already used. Three conditions keep it contained, and one
of them exists because my first attempt was wrong: without `pattern.startswith('*')`, the new branch
also swallowed patterns with a star in the middle, like `goo*le.com`.

### Where the assistant helped, and where it misled me

It helped most at the boring, wide tasks: cross-referencing every module against every test file to
find which central code had no tests at all, and reproducing the glob bug quickly once I pointed it
at the right function.

It misled me three times, and all three were the same kind of error, confident output that had never
been run:

1. **It invented an API.** My first watchdog test asserted on `event.event_results()`. No such method
   exists; the real ones are `event_result()` and `event_results_list()`, and the second is a
   coroutine that must be awaited. The test failed, then failed again after a half-fix, before I
   read the actual class.
2. **It wrote a fix whose condition was too loose**, catching patterns with a star in the middle that
   it had no business rewriting. That one would have passed my tests, because my tests did not cover
   `goo*le.com`.
3. **It claimed two files had been written that did not exist**, in the previous assignment, and I
   only discovered it when `git status` showed nothing to commit.

The subtler trap is the one the brief warns about: **every one of my 54 characterization tests passed
the first time they ran.** For characterization that is correct, since the job is to describe current
behaviour. But it is indistinguishable, from the outside, from 54 tests that assert nothing useful.
The only proof that this suite can actually fail is the red commit, where three tests failed for a
reason I could point at.

### The component I would least like to change without tests

`BrowserSession` in `browser_use/browser/session.py`. It is the largest class in the project, it
registers its own event handlers inside its constructor, and the *order* of that registration is
load-bearing in a way nothing records: the session's navigate handler runs before the security
watchdog's because of when each one is attached, which is the root of the allow-list ordering gap I
documented in the security assignment. A change that merely moved a line in `attach_all_watchdogs`
could alter security behaviour with no test anywhere objecting. Everything downstream, every action
and every watchdog, depends on that object behaving as it did yesterday.

## Testing Evolution

The brief lists this section without defining it, so I am reading it as the trajectory: where this
project's testing was, what I added, and what should come next.

**Where it was.** 122 test files under `tests/` and no coverage tooling at all, no `pytest-cov` in
`pyproject.toml` and no coverage step in CI. Tests are run per-file in a matrix, and `addopts`
contains `-x`, so a local run stops at the first failure. The suite leans heavily on real browsers,
which makes it realistic and slow: a full run here took 12 minutes and 30 of its failures were
environmental rather than real.

**What I added.** 62 tests in four files. Three characterize behaviour that had none, chosen for
centrality rather than ease: what the agent may click, how watchdogs get wired, and which inputs are
treated as sensitive. The fourth reproduces a real reported defect and now guards against its return,
asserting both the bypasses that must be blocked and the legitimate matches that must keep working.

**What should come next.** Branch coverage rather than line coverage, because the code's hard parts
are precedence chains that line coverage flatters. A second set of characterization tests for
`BrowserSession`'s handler registration order, which is currently specified only by the sequence of
two method calls. And, for the glob family specifically, a table-driven test over pattern shapes, so
the next bypass is a new row rather than a new advisory.
