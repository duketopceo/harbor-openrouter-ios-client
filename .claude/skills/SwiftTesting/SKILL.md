---
name: SwiftTesting
description: Add or review deterministic Swift tests for app logic, models, networking, and stores. USE WHEN write tests, flaky test, Swift Testing, XCTest, test coverage, regression test, or clock/timer bug. NOT FOR simulator UI automation (use IOSSimulatorQA) or SwiftUI layout review (use SwiftUIPro).
---

# SwiftTesting

A test-writing and review skill for Harbor.

## Voice Notification

**When executing a workflow, do BOTH:**

1. **Send voice notification**:
   ```bash
   curl -s -X POST http://localhost:31337/notify \
     -H "Content-Type: application/json" \
     -d '{"message": "Running WORKFLOWNAME in SwiftTesting"}' \
     > /dev/null 2>&1 &
   ```
2. **Output text notification**:
   ```
   Running **WorkflowName** in **SwiftTesting**...
   ```

The notification endpoint is optional outside LifeOS; a failed connection must not block the work.


## Workflow Routing

| Workflow | Trigger | File |
|----------|---------|------|
| **AddOrReviewTests** | "write tests", "add regression test", "fix flaky test", "review test coverage" | `Workflows/AddOrReviewTests.md` |

## Repo Ground Truth

- No test target exists. First task for any behavior change: add a testable service seam and a deterministic test command.
- Never use a live OpenRouter key in tests. Use recorded or local stub responses.
- Do not run `scripts/luke-index-watcher.py` as a build check; it only refreshes the repo index.

## Gotchas

- Never use `sleep` to wait for async work; await the condition or inject a controllable clock.
- A test that asserts current wall-clock time will fail on a slow CI runner. Inject the clock.
- Keep pure-core targets free of UI and Security imports; otherwise Linux tests stop compiling.
- Prefer one behavior per test over a single giant happy-path test. Name the failure the test prevents.
- Do not weaken a failing assertion to make CI green without proving the production behavior is correct.

## Examples

**Example 1: expiry boundary**
```
User: "Add a regression test for the stale token boundary"
-> Tests before, at, and after expiry with a fixed clock
-> Runs the core-only test command
-> Reports exact pass count
```

**Example 2: flaky network test**
```
User: "This test passes locally but fails in CI"
-> Finds time or ordering dependency
-> Injects transport/clock and removes sleeps
-> Re-runs repeatedly
```

## Sources

- [twostraws/Swift-Testing-Agent-Skill](https://github.com/twostraws/Swift-Testing-Agent-Skill)
- [AvdLee/Swift-Testing-Agent-Skill](https://github.com/AvdLee/Swift-Testing-Agent-Skill)
