# socratic-builder

Hands-on Socratic coding tutor skill for AI coding agents (Claude Code, Antigravity, Cursor, and any agent supporting `SKILL.md`).

Instead of lecturing in chat or writing the solution for you, **`socratic-builder`** pairs real project building inside your editor with strict Socratic mastery:

- **Agent owns repetitive boilerplate:** project config, folder layout, glue/wiring, failing tests (or observable CLI checks), and contract-only `TODO(human)` stubs.
- **You own core logic & terminal commands:** you implement every `TODO(human)` stub, run every build/test/CLI command yourself, and debug real output.
- **3-step hint ladder:** (1) Socratic nudge → (2) grounded file/line/doc pointer → (3) analogy or pseudocode (revealing code only on `"just tell me"`, followed by a variation check).
- **Strict mastery gate:** passing tests isn't enough — defend a *"why / edge-case"* question before leveling up a **0–5 skill map**, backed by interleaved verbal and hands-on spaced review.
- **Verify before teaching:** framework APIs, config schemas, and CLI flags are checked against official docs or local workspace files before writing tests or hints.
- **`grilling` / `/grill-me` handoff:** aligns project goal, stack, workspace mode, and boilerplate boundary before diagnostic placement and scaffolding.

## Install

### Via `skills` CLI
```bash
npx skills add karuniaperjuangan/socratic-builder
```

### Manual (Claude Code / `.agents` tools)
```bash
git clone https://github.com/karuniaperjuangan/socratic-builder.git ~/.agents/skills/socratic-builder
# Optional symlink for Claude Code
ln -sfn ~/.agents/skills/socratic-builder ~/.claude/skills/socratic-builder
```

## Usage

Trigger phrases:
- *"build-to-learn: \<project / concept\>"*
- *"teach me \<topic\> by building"*
- *"socratic build \<project\>"*
- *"learn \<framework\> hands-on"*
- Combine with `/grill-me` to lock down scope first: `/grill-me socratic build a FastAPI background job queue`

## In-Session Commands

| Command | Effect |
| --- | --- |
| `"show progress"` | Render the current 0–5 ASCII skill map and milestone status |
| `"harder"` / `"easier"` | Adjust milestone size and probe depth |
| `"scaffold more"` / `"scaffold less"` | Shift how much boilerplate the agent writes vs. leaves to you |
| `"grill me"` | Pause the build loop and invoke `grilling` to pivot scope or stack |
| `"just tell me"` | Reveal the current `TODO(human)` or command only, followed by a fresh variation check |
| `"save state"` | Emit a compact resumable block (useful inside existing repos) |
| `"resume from:"` | Restore a saved state block and continue |

## License

MIT — see [LICENSE](LICENSE).
