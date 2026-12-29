# Swift Concurrency Review

Audit one concurrency boundary at a time. Prefer proof from the compiler and tests over speculation.

## Step 0 — Sufficiency Check

1. Read the affected types and the call site.
2. If the ownership boundary is unclear, trace who creates, mutates, and consumes the state before proposing a fix.
3. Ask only if a product-level behavior choice blocks the fix.

## Steps

1. Identify the isolation boundary: main actor, custom actor, serial queue, or unisolated.
2. Trace mutable state across that boundary. List every writer and reader.
3. Check these failure modes:
   - Main-actor mutation from a nonisolated callback.
   - Unstructured `Task` with no cancellation or owner.
   - Detached tasks used for convenience.
   - Continuations resumed zero times or twice.
   - Blocking work on the main actor, including file I/O, decoding, or locks.
   - Retained self in long-lived tasks and streams.
   - `@unchecked Sendable` without a documented invariant.
4. Prefer structured concurrency and explicit cancellation. Use an actor for mutable shared state, a Sendable value snapshot for UI, and `.task` for view lifetime.
5. Check Swift language mode and iOS floor from the repo. Do not introduce newer-only APIs.
6. Run the repo's compiler/test command. Capture warnings as evidence, not as an excuse to suppress them.
7. Report severity, `path:line`, ownership trace, fix, and verification result.

## Repo Notes

- The repository currently has Swift source files but no Xcode project, `project.yml`, or `Package.swift`. There is no deterministic build or test path.
- Before any runtime work, add a reproducible project manifest and CI command; do not claim a build from source presence alone.
- Streaming chat responses must be cancellable and isolated from Keychain reads. Never log the API key or full request headers.
- `OpenRouterService` is the only network boundary; keep key access in `Keychain` and out of view state.

Harbor is not buildable from the current tree: no project manifest exists. Do not report build, test, or deploy success until that is fixed.
