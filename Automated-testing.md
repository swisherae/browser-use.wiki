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
