---
name: flakeless-tests
description: "Use when a test passes and fails without a code change, or when writing or reviewing a test that depends on time, randomness, the network, asynchronous work or shared state. Fixes the cause so the test is deterministic in any language."
license: Apache-2.0
metadata:
  author: "AlessandroRLM"
  version: "0.2"
---

# Flakeless tests

A test that passes and fails without a code change stops being evidence: people learn to re-run it until it goes green, and a real failure hides among the false ones. The goal is to find what makes the result depend on something other than the code, and remove it, so the test gives the same answer every run.

Follow the project's runner, fixtures and helpers. The rules below say what they must guarantee, not which tool to use.

## Workflow

1. **Reproduce it.** Run the test alone, in the full suite, in random order, and repeatedly. Note which of those makes it fail.
2. **Find the cause.** Match the failure pattern to a cause in the next section. Do not change the test until you know which one it is.
3. **Fix the cause, not the symptom.** A longer timeout, a retry or a skipped assertion hides the cause; it does not remove it.
4. **Prove it.** Run the test repeatedly and in random order until it passes every time.

## Causes and fixes

- **Shared state.** Fails only in the full suite or in another order. Each test builds the state it needs and leaves nothing behind: no shared records, files or globals.
- **Fixed waits.** Fails on a slow machine or under load. Wait on the condition itself (a callback, an event, or polling with a timeout), never a fixed sleep.
- **Remote services.** Fails when a service is down or slow. Replace the service at the boundary with a fake or stub; tests against the real service belong to a separate integration suite.
- **System time.** Fails at certain hours or dates. Read time from an injected clock, and set the time the test needs, including midnight, month ends and time zones.
- **Randomness.** Fails without a pattern and cannot be reproduced. Use an injected generator or a fixed seed.
- **Resource leaks.** Fails after many tests have run. Close every connection, file, thread and process the test opens, even when it fails, with the runner's teardown or a context manager.

## If It Cannot Be Fixed Now

Move the test out of the suite that blocks merges and say so in the reply. Never leave it in place to be re-run until it passes, because that trains people to ignore red.

## Guardrails

- Never re-run a failing test until it passes as a fix.
- Do not weaken an assertion to make a flaky test pass. Assert what callers can observe, not timing, the order of unordered results or internal calls.
- Run the suite with random ordering when the runner supports it, so new shared state shows up early.

## Final Response

Report the evidence, not just the outcome:

- The cause found and the failure pattern that pointed to it.
- The fix.
- The commands that showed the test passing repeatedly and in random order.
