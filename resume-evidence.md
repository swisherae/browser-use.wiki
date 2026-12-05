This page backs the browser-use entry on my resume. Each course-related bullet is quoted, followed by the artifact behind every claim in it: a commit, a file, a test, or output from my own runs.

Links to files are permanent links to a fixed commit, so they show what I measured even if branches move. Work is in my fork, [swisherae/browser-use](https://github.com/swisherae/browser-use). No upstream pull request is claimed.

## 1. Request blocking before navigation

> Implemented pre-request URL blocking in browser-use's security layer using Chrome DevTools Protocol request interception, so disallowed hosts receive zero requests from agent navigation, link clicks, redirects and popups; wrote the browser tests first (9 failed on the original code), 26 tests in total.

| Claim | Evidence |
|---|---|
| The feature | Commit [`a5c8d7d`](https://github.com/swisherae/browser-use/commit/a5c8d7db96d9ea86ec15d884ef7e98c630e1d13b) changes `browser/session.py`, `browser/watchdogs/security_watchdog.py` and `browser/profile.py`. Design note: [`docs/DESIGN.md`](https://github.com/swisherae/browser-use/blob/41853484c9b87792f087d2e479188def65d1a338/docs/DESIGN.md) |
| Zero requests from each route | In [`tests/ci/security/test_block_before_request.py`](https://github.com/swisherae/browser-use/blob/41853484c9b87792f087d2e479188def65d1a338/tests/ci/security/test_block_before_request.py), each test runs a second local server as the disallowed host and asserts that its request log is empty. Agent navigation: line 134, and line 143 for a new tab. Link click and script navigation: line 159, two cases. Redirect: line 174. Popup: line 186 |
| 9 failed on the original code | Red run on [Final project: Code Complete](https://github.com/swisherae/browser-use/wiki/FInal-project:-Code-Complete): `9 failed, 1 passed in 100.51s`. The one test that passed checks that allowed pages still load content from other hosts, so it passes before and after |
| 26 tests | `pytest --collect-only` on the file prints `26 tests collected` (22 test functions, some parametrized). Green run on the same wiki page: `26 passed in 121.61s` |
| Known limit | A host name written in non-ASCII characters (an IDN such as `bücher.test`) is compared in the wrong form. Found after the build: threat T4 in [`docs/SAD.md`](https://github.com/swisherae/browser-use/blob/final-project-0.x/docs/SAD.md) §7 |

## 2. Threat modelling

> Performed STRIDE threat modeling across 10 trust-boundary crossings, 4 misuse cases and 3 ranked threats mapped to OWASP Top 10 categories; implemented mitigations for 2 of the 3.

| Claim | Evidence |
|---|---|
| 10 trust-boundary crossings | Rows 1 to 10 in [`docs/trust-boundaries.md`](https://github.com/swisherae/browser-use/blob/41853484c9b87792f087d2e479188def65d1a338/docs/trust-boundaries.md) |
| 4 misuse cases | M1 to M4 in [`docs/misuse-cases.md`](https://github.com/swisherae/browser-use/blob/41853484c9b87792f087d2e479188def65d1a338/docs/misuse-cases.md) and [`docs/misuse-cases-fully-dressed.md`](https://github.com/swisherae/browser-use/blob/41853484c9b87792f087d2e479188def65d1a338/docs/misuse-cases-fully-dressed.md) |
| 3 threats, STRIDE and OWASP | T1 to T3 in [`docs/threat-model.md`](https://github.com/swisherae/browser-use/blob/41853484c9b87792f087d2e479188def65d1a338/docs/threat-model.md). Each one names its STRIDE category and its OWASP Top 10 2021 category: A04, A10 and A05 |
| 2 of the 3 mitigated | T1 (screenshots sent the secrets that the text redacted): commit [`162dd84`](https://github.com/swisherae/browser-use/commit/162dd844037d67c475fbc4bc72f3d6ae9daab198). T2 (requests left before the domain check ran): the feature in bullet 1. T3 (a corrupt config file is replaced with defaults) is not mitigated. See the [Security Analysis](https://github.com/swisherae/browser-use/wiki/Security-Analysis) wiki page |

## 3. Test-first bug fix and characterization tests

> Fixed a domain allow-list bypass (`*google.com` also matched `evilgoogle.com`, reported upstream as high severity) using red-green-refactor TDD, and wrote 54 characterization tests for three core modules that had none.

| Claim | Evidence |
|---|---|
| The bypass, rated high upstream | Upstream [PR #6070](https://github.com/browser-use/browser-use/pull/6070), rated high, CWE-155. My reproduction is on the [Automated testing](https://github.com/swisherae/browser-use/wiki/Automated-testing) wiki page, Part 3 |
| Red, Green, Refactor | Red: [`4a24680`](https://github.com/swisherae/browser-use/commit/4a246808fdf2d1ca8fd5a3d30dadb2f436c0d541), a failing test. Green: [`06bf61b`](https://github.com/swisherae/browser-use/commit/06bf61b1ea123338496daec58f30ea01dab17441), the fix. Refactor: [`67b3e09`](https://github.com/swisherae/browser-use/commit/67b3e09d05ba1971dd0aa93436a51ce507325591) |
| 54 characterization tests, three modules | Commit [`57aacef`](https://github.com/swisherae/browser-use/commit/57aacefffd6e14c7bed2b3a26e3efe9863e545d3) adds 54 test functions in three files. They cover clickable-element detection, watchdog wiring and enhanced-snapshot parsing |

## 4. Supply chain

> Generated a CycloneDX SBOM (237 packages), triaged it against the OSV database (22 with advisories), and traced a high-severity pypdf denial-of-service advisory to a reachable 3-step call path.

| Claim | Evidence |
|---|---|
| 237 packages | [`docs/sbom.json`](https://github.com/swisherae/browser-use/blob/41853484c9b87792f087d2e479188def65d1a338/docs/sbom.json): the `components` array has 237 entries |
| 22 with advisories | [`docs/supply-chain.md`](https://github.com/swisherae/browser-use/blob/41853484c9b87792f087d2e479188def65d1a338/docs/supply-chain.md) |
| pypdf, 3 steps | Same file, section "Is it reachable?". The `read_file` action (`tools/service.py:1798`) calls `FileSystem.read_file`, which calls `pypdf.PdfReader` (`filesystem/file_system.py:701`). The advisory is GHSA-5jq2-8x83-x246, rated high, for availability only |

## 5. Architecture document and refactoring

> Authored a 46-page software architecture document (use cases, domain model, sequence diagrams, GRASP analysis, decision records) and refactored the AI-provider lookup from an 8-branch conditional to a Factory Method registry.

| Claim | Evidence |
|---|---|
| The document | [`docs/SAD.md`](https://github.com/swisherae/browser-use/blob/final-project-0.x/docs/SAD.md): 12 numbered sections, 5 decision records, and 20 diagrams with their source in [`docs/diagrams/`](https://github.com/swisherae/browser-use/tree/final-project-0.x/docs/diagrams). Commit: [`9f887c8`](https://github.com/swisherae/browser-use/commit/9f887c8f4f79a7cf3bdc44d64acbfbf2da0b15c3) |
| 46 pages | The PDF of `docs/SAD.md` submitted for the course is 46 Letter pages |
| 8 branches to a Factory Method | Commit [`479072d`](https://github.com/swisherae/browser-use/commit/479072dbd728db7ec4881e13ba8bbf3b32869d06). The decision and its alternatives are ADR-5 in the SAD. See also the [Design Patterns](https://github.com/swisherae/browser-use/wiki/Design-Patterns) wiki page |

## How these were made

I used an AI coding assistant throughout the course. What it did and what I did, for each assignment, is recorded in [`docs/ai-use-log.md`](https://github.com/swisherae/browser-use/blob/final-project-0.x/docs/ai-use-log.md) and in the AI section of each wiki page.