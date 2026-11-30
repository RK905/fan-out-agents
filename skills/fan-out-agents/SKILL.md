---
name: fan-out-agents
description: Use when there are two or more independent problems (separate failing test files, unrelated bugs, distinct subsystems) that can be worked on at the same time. Checks that the tasks really are independent, sends each to its own subagent with a self-contained brief, then checks for conflicts and verifies the combined result.
---

# Fan Out Agents

Several unrelated problems handled one after another cost time and fill your context with details you'll never need again. Give each one to a fresh subagent, run them all at once, and keep your own context for coordinating. Splitting only pays off when the pieces are actually independent, so check that first.

## 1. Check independence

Group the work by root cause or subsystem, not by symptom. Fan out only if **every** answer below is "no":

- Could fixing one problem change or fix another? (Several failures that started after the same commit often share a cause.)
- Would two tasks edit the same files, or the same functions?
- Do they share mutable state while running: a database, fixtures, ports, a build directory, generated files?
- Do you still not know what's broken? If so, investigate first; you can't scope a task you don't understand.

If any answer is "yes", keep those pieces together in one task or run them in sequence. Mixed results are fine: fan out the independent groups and keep the rest for yourself.

Two to five agents is usually right. More than that and integration becomes the bottleneck.

## 2. Write one brief per task

Subagents don't see your conversation. Each brief has to stand on its own:

```
Goal:        Make the 3 failing tests in src/agents/abort.test.ts pass.
Context:     Failing test names and the exact error output (pasted).
             What changed recently, if it's relevant.
Scope:       Only edit src/agents/abort.ts and its test file.
Constraints: Don't raise timeouts or skip tests to pass; find the real cause.
             Don't touch shared config or other test files.
Return:      Root cause, files changed, how you verified it, anything left unresolved.
```

Common mistakes: "fix the tests" (too broad), "fix the race condition" (no location, no error text), no file boundary (the agent refactors half the repo), and no return format (you can't tell what changed).

## 3. Dispatch together

Start every subagent in the **same** turn, with multiple tool calls in one response. One call per turn runs them in sequence and gives up the speedup. If tasks will edit code at the same time and your harness supports it, give each one its own git worktree or branch.

## 4. Integrate and verify

When they return:

1. Read each report. Treat "fixed" as a claim until you've checked it.
2. Look for overlap: `git diff --stat`, or the file lists in the reports. If two agents touched the same file, review those hunks by hand.
3. Run the **full** test suite (or the project's real check) on the combined result. Passing separately doesn't mean passing together.
4. Spot-check at least one diff per agent for shortcuts: skipped tests, longer timeouts, assertions weakened until they pass.
5. Report per task what was found and fixed, plus anything still open.

If the combined run fails, look at the interaction yourself rather than dispatching again blind.
