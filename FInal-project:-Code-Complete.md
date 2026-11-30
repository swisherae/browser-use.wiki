# Final Project: Code Complete

**Feature:** browser-use's URL policy (`allowed_domains`, `prohibited_domains`, `block_ip_addresses`) is now enforced inside Chrome **before** a navigation request is sent. Before this change, the policy was checked after the request had already reached the disallowed site, and for link clicks and redirects it was not checked at all.

| | |
|---|---|
| Branch | [`5099-block-disallowed-navigation-before-request`](https://github.com/swisherae/browser-use/tree/5099-block-disallowed-navigation-before-request) |
| Design note and rejected alternatives | [`docs/DESIGN.md`](https://github.com/swisherae/browser-use/blob/5099-block-disallowed-navigation-before-request/docs/DESIGN.md) |
| Pull request description | [`docs/PR.md`](https://github.com/swisherae/browser-use/blob/5099-block-disallowed-navigation-before-request/docs/PR.md) |
| Addresses | Partially addresses #5815 ("allowed_domains / prohibited_domains only gate agent-initiated navigation"), found after implementation; see Prior art below |
| Related | #5293 (URL allowlisting), #5857 (similar approach), #5099 (`javascript:` and `chrome://` URLs) |
| Target line | browser-use 0.x (upstream branches `0.x` / `0.13.x`). Upstream 1.0 removed these files and ships an equivalent guard |
| Builds on | My Security Analysis: trust-boundary crossing 4 (Chrome to website) and Misuse Case 1 (exfiltrate data in a blocked URL) |

## The problem, measured

With `allowed_domains=['localhost']` and two local servers (`localhost` allowed, `127.0.0.1` not):

| How the browser reaches the disallowed URL | Request reached the disallowed server? | What happened |
|---|---|---|
| Agent `navigate` | Yes | Error raised only after the page had loaded |
| Link click or `window.location` in page script | Yes | Nothing: the tab stayed on the page |
| Allowed URL that redirects (302) to it | Yes | Nothing: the redirect check compared the requested URL, not the final one |
| Popup (`window.open`) | Yes | The tab was closed afterwards |

A malicious page could make the agent send data to any host in a URL (`https://attacker/?d=<secret>`), and the allow-list never stopped it.

## Why it qualifies (the five scope tests)

| Scope test | How this feature meets it |
|---|---|
| Touches existing files | `browser/session.py`, `browser/watchdogs/security_watchdog.py`, `browser/profile.py` |
| A real rejected alternative | Reordering the event handlers fixes only agent navigation, not clicks, redirects or popups. Checking in `Tools` has the same gap. Chrome policies or a proxy cannot be applied per session. Intercepting every request type would slow and break pages |
| Changes something public | New `BrowserProfile.intercept_navigation_requests` setting, a new `BrowserSession.set_navigation_request_policy()` method, and changed blocking behaviour |
| Tests at two levels | 15 unit tests and 11 system tests driving real headless Chrome |
| More than a five-minute review | Changes event ordering, CDP request interception and the proxy-authentication path |

## Design in brief

Python code in `BrowserSession` uses Chrome's DevTools Protocol (`Fetch.enable`, documents only, request stage) to make Chrome **pause every page load and ask first**. Each paused request is checked with the existing `SecurityWatchdog._is_url_allowed`, then continued or failed with `BlockedByClient`. Agent navigation is also checked before any command is sent, which is the only gate for `javascript:` and `chrome://` URLs.

**Revision found while building:** the CDP library keeps exactly one callback per event, and proxy authentication already used the paused-request event. So the session owns the single handler, and `SecurityWatchdog` supplies only the yes/no decision. The full reasoning is in DESIGN.md, Revisions 1 to 3.

## Prior art found after building

I designed and built this without reading the items below, and found them afterwards (DESIGN.md, Revision 3).

| Date | What |
|---|---|
| Sep 15 | **#5815** reports this gap for 0.x. No maintainer reply; marked stale Nov 16 |
| Sep 20 | **#5857**, a community PR with a similar approach. Open, never reviewed |
| **Nov 5** | A maintainer adds **`Guard`** to the 1.0 rewrite (`browser_use/domains.py`): the same browser-level `Document` interception and main-frame test, with iframes and subresources allowed |
| Nov 9 | 1.0.0 released with that fix |
| **Nov 23** | My design and feature, on 0.x |

**What this means.** Upstream fixed this in 1.0 before I started, and 1.0 deleted the files this change modifies, so it targets the 0.x line, where #5815 is still unfixed. An independent design reaching the same mechanism, main-frame test and scope is good evidence the core decision was right. 1.0 made one choice I did not consider and would now pick: **running the guard on its own CDP connection**, which avoids the single-handler conflict that forced my Revision 1. Compared with #5857, my change also blocks tabs created with a URL already set, which #5857 lists as a limitation, while #5857 covers more routes (history navigation, tab switching).

## Acceptance criteria

With a policy that disallows host D:

1. ✅ Agent navigation to D: D receives **zero** requests, and the agent's error names the policy.
2. ✅ A link click or script navigation to D from an allowed page: zero requests, and nothing from D is loaded.
3. ✅ An allowed URL that redirects to D: zero requests, and the agent is told it was blocked, not "site unavailable".
4. ✅ A new tab or popup to D: zero requests.
5. ✅ Allowed pages still load images and iframes from other hosts. Subresources are deliberately not filtered.
6. ✅ `intercept_navigation_requests=False` restores the old behaviour.
7. ✅ Sessions without a URL policy do not enable interception.
8. ✅ Pages still load through an authenticated proxy.

**Deliberately out of scope:** filtering subresources and iframes, fixing `NavigationCompleteEvent.url` (it reports the requested URL, not the final one), and making `BrowserProfile` reject unknown settings. Before this change, a misspelled setting was silently ignored.

## Project rules I had to follow

From the contributing guide (<https://docs.browser-use.com/open-source/contributing>):

- *"One regression test per bug, failing before your fix."* The system tests were written first and run against the unchanged code. 9 failed, each because the disallowed server logged the request.
- *"Don't add example files to show off a feature."* No example was added.
- *"The code uses tabs, `uv`, and modern typing (`str | None`)"* and *"CI runs the same pre-commit hooks and `uv run pyright`."* Every hook passes on the changed files: yesqa, codespell, pyupgrade (`--py311-plus`), ruff check and format at the pinned 0.12.10, pyright, and the file checks.
- Documentation lives in a separate repository (`browser-use/sdk`), so the docs change is listed in the PR description rather than made here.

Not stated in the guide, so I matched the repository instead:

- **Branch names** follow upstream's `<issue>-<slug>` pattern (for example `3168-custom-timeout-for-download`). The branch is named after #5099 because I found #5815 only after pushing; I kept the name so submitted links keep working.
- **Commit messages** follow upstream's Conventional Commits style (`feat(security):`, `docs:`). No sign-off lines are required, but upstream requires a **Contributor License Agreement**: the CLA Assistant bot asks every PR author to sign before merging.
- **The project's `CLAUDE.md`**: tabs, logging kept in `_log_...` methods, a pydantic `Field` for the new setting, real browsers and `pytest-httpserver` in tests with no mocks, and no remote URLs in tests.
- **One rule I first worked against:** `CLAUDE.md` says all CDP client management lives in `session.py`, but five watchdogs register their own CDP listeners, and my first design copied them. Building it showed that the paused-request event can only have one handler, which moved the code into `session.py` and back in line with the rule.

## Test output

**Red run**, before any production code changed (the first 10 tests, abridged):

```
E   AttributeError: 'BrowserProfile' object has no attribute 'intercept_navigation_requests'
E   AssertionError: the agent navigation reached the disallowed host
E   assert ['/agent', '/favicon.ico'] == []
E   AssertionError: assert ['/agent-tab', '/favicon.ico'] == []
E   AssertionError: assert ['/clicked', '/favicon.ico'] == []
E   AssertionError: assert ['/redirected', '/favicon.ico'] == []
E   AssertionError: assert ['/popup', '/favicon.ico'] == []
=================== 9 failed, 1 passed in 100.51s (0:01:40) ===================
```

The one test that passed checks that allowed pages still load content from other hosts, so it should pass both before and after.

**Feature tests on the final code:**

```
uv run pytest -v tests/ci/security/test_block_before_request.py
======================= 26 passed in 121.61s (0:02:01) ========================
```

Re-run on Nov 29 after rebasing the branch onto its 0.x base: `26 passed in 121.59s`.

**Proving the tests can fail.** I deliberately broke the code twice:

- Removing the line that registers the shared handler made the proxy test fail, with the page hanging until the 30-second navigation timeout.
- Undoing the self-review fix made its regression test fail. A refused connection was reported as "Navigation to …/clicked blocked by security policy".

**Full existing suite** (Windows 11, Python 3.12, `uv sync --all-extras`):

```
uv run pytest tests/ci
========== 43 failed, 1316 passed, 30 skipped in 1105.56s (0:18:25) ===========
```

| Area | Failures |
|---|---|
| `test_beta_agent.py` | 21 |
| Integrations: bash tool tests (`test_anthropic_browser_use.py`, `test_openai_browser_use.py`) | 6 |
| Browser: iframes, tabs, DOM serializer, screenshot | 8 |
| `test_cloud_hints.py` | 5 |
| Config path, `bu-latest` model alias, skill-install docs | 3 |

**Did my change cause any of these?** I did not rerun the 43 on the code before my change, but none of them involve it:

- No failure message mentions the feature's code. All 26 feature tests passed inside the same full run.
- The causes are environment and platform problems: `Browser Use Bash currently requires a POSIX host with /bin/bash` (Windows), Windows `charmap` encoding errors on emoji output, an invalid Windows temp path, a missing `browser-use-terminal` binary, and `'LLM' object has no attribute 'supports_vision'` in the beta agent.
- The interception only switches on when a URL policy is set. Eleven of the twelve failing test files never set `allowed_domains`, `prohibited_domains`, `block_ip_addresses` or a proxy. The twelfth (`test_beta_agent.py`) does, but its failures are the `supports_vision`, encoding, path and terminal errors above.

**Pyright** over the whole project reports 17 errors, **none in files this feature changed**. Four are Unix-only APIs (`os.mkfifo`, `signal.SIGKILL`) flagged because I run on Windows. Thirteen are in my own A7 characterization tests, which pass plain dicts where pyright expects CDP types, and will be fixed separately.

## Self review notes

I read the full diff against the 0.x base (`git diff main-coursework...HEAD`) top to bottom. Three things I changed as a result:

1. **A real bug.** The session remembers which tab had a request blocked, so it can tell the agent "blocked by security policy" instead of "site unavailable". That record was only cleared on an agent navigation, so a block left by a page click could relabel a later, unrelated failure. I now only use the record when the failure really is `ERR_BLOCKED_BY_CLIENT`, and always clear it. A regression test fails without the fix.
2. **Logging moved** into `_log_policy_check_failed` and `_log_blocked_request`, as the project's `CLAUDE.md` asks.
3. **Requests with no frame id** are no longer recorded under an empty key.

**The part a reviewer is most likely to object to:** removing the proxy-authentication code's own paused-request handler, which had no tests. Only one handler can exist on the shared CDP client, so keeping both was not an option: they would silently replace each other. To protect it, every paused request is answered in a `finally` and blocked if the check crashes, and a test with a password-protected proxy fails if the shared handler stops working.

**Two of my own test assertions were wrong at first, not the code.** One checked the tab's URL, but Chrome keeps the attempted URL on its "blocked" error page even though nothing was loaded. The test now checks the document actually loaded. The other did not expect Chrome to also request the favicon.

## AI Use Log

**Tool:** Claude Code in VS Code, running Claude Opus 5.5. **When:** November 22–29, 2026. The full log is on the `Build_notes` branch: [`docs/ai-use-log.md`](https://github.com/swisherae/browser-use/blob/Build_notes/docs/ai-use-log.md).

| Part | What I asked for | What the AI did |
|---|---|---|
| Choosing a feature | Options to implement | Read the upstream issue tracker and my security analysis, checked each candidate was not already implemented, and proposed five options against the scope tests. I chose this one |
| Design | The design note | Measured the current behaviour with throwaway scripts, then wrote `docs/DESIGN.md` with alternatives, architecture, coupling, GRASP principles, security and compatibility |
| Assumptions | Verify before building | Tested four assumptions in Chrome. One was false, and it was recorded as Revision 1 rather than edited out |
| Build | Red, then green | Wrote the failing system tests first, then the feature, unit tests and a proxy test. Deliberately broke the code to prove the tests can fail |
| Project rules | Follow the contributing guide | Matched upstream's branch and commit conventions, and ran every pre-commit hook's tool at its pinned version, because pre-commit needs Python 3.11 and I have 3.12 |
| Self review and PR | Read the diff, write `docs/PR.md` | Found and fixed a bug in its own code, and wrote the PR description for an upstream reviewer |
| Environment | Fix a test that would not load | Found that my environment lacked optional packages, installed `uv` for my user (my choice of method), synced, and stopped an orphaned test process that was locking files |
| Prior art | Is there an issue for this? | Found #5815, PR #5857 and upstream 1.0's equivalent `Guard`; recorded them as DESIGN.md Revision 3 and retargeted the change to 0.x |

**What I did myself:** chose the feature, decided to keep this feature after learning that upstream 1.0 already has an equivalent, provided the brief and the contributing-guide link, chose the branch name and base, approved every commit, merged my notes branch into `main`, and chose how to install `uv`.

**Where the AI was wrong:**

- **Its first design** had `SecurityWatchdog` register its own CDP listener, as other watchdogs do. Reading the library showed a second registration silently replaces the first. It was caught by testing the assumption before building on it.
- **It missed a design alternative.** A separate CDP connection, which upstream's 1.0 `Guard` uses, would have avoided the single-handler conflict. It was found only after building, while researching prior art.
- **Two test assertions** were wrong (the tab URL, and the favicon). They were caught when tests failed even though the blocked server had received nothing.
- **It introduced a bug** (a stale block record mislabelling a later error). It was caught in self-review and proven with a test.
- **It overstated the link to #5099** in the first PR description and commit message; #5815 was the right issue. Corrected in the docs.
- **Its first full test run tested nothing.** pytest stopped at an import error caused by my environment. It reported that result as "1 error, 0 tests", not as a pass.
- **It nearly rebased onto the wrong base** (`origin/main` after `main` had become 1.0). It caught this before running the command.
- **One experiment was inconclusive.** The agent's real click action did not navigate in headless Chrome, and the design note says so instead of claiming a result.