# Add or Review Tests

Write tests that fail for the real bug and pass only when behavior is correct.

## Step 0 — Sufficiency Check

1. Read the behavior change, existing test target, and test command.
2. If no test target exists, add one only when the change justifies it, or state why verification is blocked.
3. Do not ask the user to restate acceptance criteria that are already in the request or repo docs.

## Steps

1. State the behavior to prove and the smallest seam that exposes it.
2. Choose the framework:
   - Swift Testing for new unit tests when the repo supports it.
   - XCTest for XCUITest, UI automation, or targets that already require it.
3. Make the test deterministic:
   - Inject clocks, UUIDs, transport, and timers.
   - No real network, no live API keys, no sleeping.
   - Await async work; use `@MainActor` when the code under test is isolated.
4. Cover the bug's boundary cases: empty, malformed, stale, unauthorized, retry, cancellation, or off-by-one as relevant.
5. Confirm the test fails without the fix when reproducing a bug, then passes with it.
6. Run the narrow test first, then the repo's full relevant suite.
7. Report command, pass/fail counts, and any untested hardware-only path.

## Repo Notes

- No test target exists. First task for any behavior change: add a testable service seam and a deterministic test command.
- Never use a live OpenRouter key in tests. Use recorded or local stub responses.
- Do not run `scripts/luke-index-watcher.py` as a build check; it only refreshes the repo index.

Harbor is not buildable from the current tree: no project manifest exists. Do not report build, test, or deploy success until that is fixed.
