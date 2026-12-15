---
name: flakeless-tests
description: Deterministic tests in any language. Use when writing, fixing or reviewing a test, or when a test passes and fails without a code change.
license: Apache-2.0
metadata:
  author: "AlessandroRLM"
  version: "0.1"
---

# Flakeless tests

A test that passes and fails without a code change stops being evidence: people learn to re-run it until it goes green, and a real failure hides among the false ones. Follow the project's runner, fixtures and helpers; these rules say what they must guarantee.

| Rule | Summary |
|------|---------|
| A flaky test is a bug | Never re-run a test until it passes. Find the cause below and fix it. If it cannot be fixed now, move it out of the suite that blocks merges and say so, so it stops training people to ignore red. |
| Isolation | Each test builds the state it needs and leaves nothing behind: no shared records, files or globals between tests. The suite passes in any order; run it with random ordering when the runner supports it. |
| No sleep | Never wait a fixed time for asynchronous work. Wait on the condition itself (a callback, an event, or polling with a timeout), so the test is as fast as the work and fails with a clear timeout. |
| Remote services at the boundary | A unit test never calls a real network service. Replace it at the boundary with a fake or stub. Tests against the real service belong to a separate integration suite. |
| Injected clock | Code under test reads time from an injected clock, never from the system. The test sets the time it needs, including midnight, month ends and time zones. |
| Seeded randomness | Randomness comes from an injected generator or a fixed seed, so a failure reproduces. |
| Resource cleanup | Close every connection, file, thread and process the test opens, even when it fails, with the runner's teardown or a context manager. A leak shows up later as a failure in an unrelated test. |
| Assert behavior | Assert what callers can observe, not timing, ordering of unordered results or internal calls, which change without the behavior changing. |
