# Stage 4: Test

Evaluation runs continuously throughout implementation.

**Commits:** the diff and its tests

## Details

### Give Claude a feedback loop so it can verify its own work

Sessions check their own work first by running the tests and the build and taking a screenshot of the result, and Claude iterates until all checks pass. The engineer's job is to set up these feedback loops.

1. Create tests that exit with a non-zero code on failure.
2. Put the commands, and what a passing result looks like, in `CLAUDE.md`.
3. Make the target explicit.
4. For bug fixes, write the failing test first.
5. For UI work, provide visual tools.
6. Make verification part of the definition of done in `CLAUDE.md`.
7. Prevent the loop from breaking protected parts of the codebase.

### Continuous evals in CI

A live suite evaluates tasks regardless of which model or prompt is used.

1. Collect 20–50 real, recent tasks with their positive outcomes.
2. Write each task as an eval by describing the acceptable conditions.
3. Run the suite on a schedule or whenever `CLAUDE.md` changes.
4. Use the results to gate changes.
5. When a production incident happens, the responsible team writes an eval for it, and the eval becomes a regression test in the live suite.

### Who does what

| Role | Responsibility |
| --- | --- |
| Claude | Writes tests for new features, runs them, and iterates until they pass |
| Engineer (human) | Builds the feedback loops, approves changes to existing tests, and owns the eval suite |
| Responsible team (human) | Writes a regression eval for every production incident |

## Recommendations

### Best practices

- Let Claude generate tests for every new feature, but require a human to approve every commit that changes existing tests. Otherwise a failing check can be "fixed" by weakening the test.
- Write the failing test first for every bug fix, so the fix is proven.
- Keep test commands and the expected output in `CLAUDE.md`, so every session verifies the same way.
- For UI work, run browser tests at both desktop and phone widths, and check for horizontal scrolling.

### Security

The feedback loop must not be able to break protected parts of the codebase. Protect test fixtures, governance files and secrets with hooks, not with instructions.

### Deterministic first

- Run cheap deterministic checks first: format, lint, unit tests and policy scripts. Start model-based evals only when those pass.
- Keep tests deterministic: no retries to hide flakiness, no network calls in unit tests, and fixed seeds and clocks.
- Rerun the eval suite only when its inputs change, such as `CLAUDE.md`, the skills or the model version, instead of on every commit.

### Example from this repository

This site uses Node's built-in `node:test` runner for unit tests of the server, the database, the Markdown renderer, the hooks and the policy scripts. It uses Playwright for browser tests of the W3.CSS interface. Both exit non-zero on failure.

## Future research questions

- How should an eval suite of 20–50 tasks be selected so that it stays representative as the codebase changes?
- How can an eval stay independent of the model and the prompt while still catching regressions in either?
- What does one run of the eval suite cost, and what is the best schedule, balancing cost against detection speed?
- Which kinds of visual verification, such as screenshot diffs or accessibility trees, give the most reliable signal for UI changes?
- How can tests that were weakened to make a check pass be detected automatically?

---

← [Stage 3: Build](Stage-3-Build) · [Stage 5: Deploy](Stage-5-Deploy) →
