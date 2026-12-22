# socratic-builder

Hands-on Socratic coding tutor skill for AI coding agents (Claude Code, Antigravity, Cursor, and any agent supporting `SKILL.md`).

Instead of lecturing in chat or writing the solution for you, **`socratic-builder`** pairs real project building inside your editor with strict Socratic mastery and durable learning practices:

- **Agent owns repetitive boilerplate:** project config, folder layout, glue/wiring, truly failing tests (or observable CLI checks), and contract-only `TODO(human)` stubs.
- **You own core logic & in-scope terminal commands:** you implement every `TODO(human)` stub, run in-scope build/test/framework CLI commands yourself, and debug real output (while the agent can step in to adjust the learning environment or fix out-of-scope setup/tooling snags).
- **0–5 Adaptive Toolbelt & Fading Scaffolding:** scales in-file `TODO(human)` references to your skill level so beginners don't stall on API lookup while advanced checks fade to cold recall (`0–1/5`: deep-linked official doc URLs + isolated Tufte-style `./reference/mN-<slug>.html` parallel-domain cards with zero state leakage → `2/5`: doc URLs + API names only → `3/5`: contract-only → `4–5/5` / spaced review: cold retrieval).
- **Low-friction knowledge, high-friction skill:** brief, cited 2–4 sentence micro-explainers *only* for genuinely new, non-derivable APIs, followed by high-friction coding, terminal execution, and defense to build long-term storage strength.
- **3-step hint ladder:** (1) Socratic nudge → (2) grounded file/line/primary-doc pointer → (3) analogy or pseudocode (revealing code only on `"just tell me"`, followed by a variation check).
- **Strict mastery gate & retention:** passing tests isn't enough — defend a *"why / edge-case"* question (anti-clue formatted) before leveling up a **0–5 skill map**, backed by alternating verbal and hands-on spaced review.
- **Clean sandbox state & isolated references:** maintains `.socratic-builder.md` in greenfield sandboxes (Mission + Out-of-Scope guard, Curated Primary Resources, Earned Glossary, and decision-grade Learning Records with supersession) while serving `0–1/5` primitives in isolated `./reference/mN-<slug>.html` docs (never leaking future milestones or internal notes) and keeping existing repos file-free. Export earned takeaways anytime with `"export cheatsheet"`.
- **Optional grilling (zero external dependencies):** starts immediately with sensible defaults unless you ask to be grilled first; if you invoke `/grill-me` or `"grill me"`, uses an installed `grilling` skill or falls back to a built-in scoping interview automatically.

## Files

- [`SKILL.md`](./SKILL.md) — core guardrails, phases, build loop, and mastery rules
- [`STATE-AND-REFERENCE.md`](./STATE-AND-REFERENCE.md) — progressive-disclosure schemas and rules for `.socratic-builder.md`, `CHEATSHEET.md` / `cheatsheet.html`, and the 0–5 Adaptive Toolbelt fading ladder

## Install

### Via `skills` CLI
```bash
npx skills add karuniaperjuangan/socratic-builder
```

### Manual (Antigravity, Claude Code, Codex, Cursor, OpenCode, Copilot)
```bash
# Universal .agents location (auto-discovered by Antigravity, Codex, and .agents-compatible harnesses)
git clone https://github.com/karuniaperjuangan/socratic-builder.git ~/.agents/skills/socratic-builder

# Optional symlink for Claude Code
ln -sfn ~/.agents/skills/socratic-builder ~/.claude/skills/socratic-builder

# Optional symlink for Antigravity global config (if not using ~/.agents/skills)
ln -sfn ~/.agents/skills/socratic-builder ~/.gemini/config/skills/socratic-builder
```

## Usage

Invoke explicitly (model auto-invocation is disabled via `disable-model-invocation: true` and `agents/openai.yaml`):
- `/socratic-builder <project / concept>` *(starts cleanly with quick defaults — grilling skipped)*
- Optional deep scoping first (works with or without an external `grilling` skill installed): `/grill-me /socratic-builder a FastAPI background job queue`

## In-Session Commands

| Command | Effect |
| --- | --- |
| `"show progress"` | Render the current 0–5 ASCII skill map and milestone status |
| `"harder"` / `"easier"` | Adjust milestone size and probe depth |
| `"scaffold more"` / `"scaffold less"` | Shift how much boilerplate the agent writes vs. leaves to you |
| `"grill me"` | Pause the build loop and run a scoping interview (via `grilling` if installed, or built-in fallback) to pivot Mission, stack, or boundaries |
| `"just tell me"` | Reveal the current `TODO(human)` or command only, followed by a fresh variation check |
| `"export cheatsheet"` | Distill earned patterns, verified CLI commands, gotchas, glossary, and primary docs into `CHEATSHEET.md` (or printable `cheatsheet.html` if asked) |
| `"save state"` | Emit a compact resumable block (useful inside existing repos) |
| `"resume from:"` | Restore a saved state block and continue |

## License

MIT — see [LICENSE](LICENSE).
