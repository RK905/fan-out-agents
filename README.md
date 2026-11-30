# fan-out-agents

An agent skill for splitting independent problems across parallel subagents, giving each one a brief that stands on its own, and checking that the combined result still works.

Works with Claude Code and any agent harness that loads `SKILL.md` skills.

## Why

Parallel subagents can turn a long run of sequential debugging into a few minutes. They can also make a mess:

- **False independence.** Five failures with one shared cause become five agents patching symptoms of the same bug.
- **Context-free briefs.** "Fix the race condition" reaches a subagent that has never seen your conversation, so it guesses.
- **Collisions.** Two agents edit the same file or share a test database, and the merged result breaks.
- **Trusting reports.** "All fixed" from each agent, but nobody ran the full suite on the combined change.

This skill checks independence first, sends focused briefs, and verifies everything together at the end.

## How it works

```
  several problems
        │
        ▼
  1. Independence check ── shared cause? shared files? shared state? still unknown?
        │                    any "yes" → keep those pieces together / run in sequence
        ▼
  2. One brief per task ── Goal · Context · Scope · Constraints · Return
        │
        ▼
  3. Dispatch together ─── all subagents in one turn (worktree each if they edit code)
        │
        ▼
  4. Integrate ─────────── check overlap → full suite → spot-check diffs → report
```

## Install

**Claude Code (personal, all projects):**

```bash
git clone https://github.com/RK905/fan-out-agents /tmp/foa
cp -r /tmp/foa/skills/fan-out-agents ~/.claude/skills/
```

**One project only:** copy `skills/fan-out-agents` into `<project>/.claude/skills/`.

**Other harnesses:** point your agent at `skills/fan-out-agents/SKILL.md`. Codex, Cursor, Gemini CLI, and others can load it as an instruction file or rule. Parallel dispatch needs a harness that can run more than one subagent at a time.

## Usage

The skill triggers on its own when the agent has two or more independent problems in front of it. You can also call it directly:

```
/fan-out-agents
```

| Input | What it is | Example |
|---|---|---|
| `problems` | The failures, bugs, or tasks to split up | 6 failing tests across 3 files |
| `boundaries` | Files or areas each agent may touch (optional; inferred if missing) | `src/agents/*` only |
| `check command` | How to verify the combined result (optional) | `pnpm test` |

**Example session:**

```
You:   After the refactor, abort.test.ts, batch.test.ts and approval.test.ts are failing.

Agent: Independence check: three different modules, no shared files or fixtures,
       failures have different errors. Fanning out to 3 subagents.

       [3 subagents run in parallel]

       - abort: fixed-delay sleeps raced the abort signal → event-based waiting (test only)
       - batch: threadId nested in the wrong event field → fixed in batch.ts
       - approval: test asserted before async execution finished → await completion
       No overlapping files. Full suite: 412 passed.
```

## Tips

- Paste exact error output into the request. The agent passes it straight into the briefs.
- If you suspect a shared cause, say so. The skill will investigate once before splitting.
- It pairs well with [root-cause-first](https://github.com/RK905/root-cause-first) (what each subagent should do) and [proof-before-done](https://github.com/RK905/proof-before-done) (verifying the combined result).

## Credits

Based on the `dispatching-parallel-agents` skill from [obra/superpowers](https://github.com/obra/superpowers) by Jesse Vincent, licensed under MIT. See [NOTICE](NOTICE) for what changed.

## License

MIT. See [LICENSE](LICENSE).
