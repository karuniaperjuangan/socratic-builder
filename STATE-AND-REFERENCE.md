# State & Reference Formats

Disclosed reference for [`SKILL.md`](./SKILL.md). Load when initializing or updating `.socratic-builder.md`, scaffolding a `0–2/5` milestone toolbelt, promoting an Earned Glossary term or Learning Record, or exporting a cheat sheet (`"export cheatsheet"` / completion).

---

## 1. `.socratic-builder.md` Structure (Greenfield Sandbox Only)

Keep `.socratic-builder.md` compact and scannable at the project root. Omit this file entirely inside existing codebases (use `"save state"` / `"resume from:"` instead).

```markdown
# Socratic Builder State — <project>

## Mission
- **Why:** <1–2 sentences: concrete real-world outcome the user is chasing, not "learn X">
- **Success looks like:** <2–3 observable capabilities or built artifacts>
- **Stack & Constraints:** <framework, language, hardware/time limits, boilerplate mode>
- **Out of scope:** <adjacent topics explicitly deferred to protect focus>

## Milestone Checklist
- [x] **M1** — <milestone title> (`path/to/file`)
- [ ] **M2** — <milestone title> *(in progress)*

## Current Skill Map
```text
Topic: <topic> — <project>              overall: ██████░░░░ 58%
-----------------------------------------------------------------
subskill A            [████████░░]  4/5  * independent
subskill B            [██████░░░░]  3/5  <- current focus (M2)
-----------------------------------------------------------------
```

## Curated Resources (Primary Sources)
- [<Title>](https://...) — <1 line: what it covers and when to reach for it>
- **Gaps:** <optional: topics where no high-trust primary source was found>

## Earned Glossary
- **<Term>:** <1–2 sentence definition of what it IS.> _Avoid:_ <sloppy aliases>

## Learning Records
- **LR-01 [active]:** <1–2 sentences: proven non-trivial insight, stated prior-knowledge depth, corrected misconception, or mission shift — and why it changes what comes next.>
- **LR-02 [supersedes LR-01]:** <updated understanding>

## Active Milestone Toolbelt (0–1/5 Only — Pruned After Step C)
- *(Included only while the active milestone's subskill is at `0/5` or `1/5`; deleted once Step C passes.)*
```

---

## 2. Section Rules (Prune Ruthlessly)

### Mission
- **Concrete over abstract:** Push back on vague goals (*"learn Rust"*) toward observable outcomes (*"ship a CLI parser with property tests"*).
- **Revise on drift:** When the user pivots scope via `"grill me"`, update `## Mission` and add a Learning Record noting the shift.
- **Keep it short:** Never exceed ~10 lines; this is a compass, not a spec doc.

### Curated Resources
- **High-trust primary sources only:** Official documentation, RFCs, language/framework specs, and authoritative references actually verified during the session. Exclude marketing posts and unverified blogs.
- **Annotated & capped:** Keep ~5–10 sharp entries max, each with a one-line *"use for"* note. Prune shallow or off-mission links rather than letting the list grow stale.
- **Surface gaps explicitly:** If no authoritative source exists for a milestone area, note it under `Gaps` instead of filling from unverified memory.
- **Cite inline:** Reference these exact sources in Step A micro-explainers and Rung-2 hint pointers.

### Earned Glossary
- **Earned, never pre-loaded:** Promote a term only *after* the user demonstrates understanding in Step C (working code + Socratic defense). Never pre-populate definitions for concepts not yet earned.
- **Opinionated & tight:** 1–2 sentences stating what the term *is*, plus `_Avoid_` for sloppy or ambiguous aliases.
- **Adhere everywhere:** Once a term enters the Earned Glossary, use that exact canonical term in later milestones, hints, and defenses; revise in place if understanding deepens.

### Decision-Grade Learning Records
- **Record only four triggers:**
  1. Non-trivial demonstrated understanding (sets a higher floor so future milestones skip basics).
  2. Stated prior knowledge with claimed depth (prevents re-teaching).
  3. Corrected misconception (feeds the spaced-review queue and anticipates related traps).
  4. Mission shift (cross-references `## Mission`).
- **Never a journal:** Skip turn-by-turn activity logs, merely-covered material without evidence, and definitions already in `## Earned Glossary`.
- **Supersede, don't erase:** When later mastery corrects or deepens an earlier record, mark the older entry `[superseded by LR-NN]` so conceptual evolution stays visible.

---

## 3. Cheat Sheet Export (`"export cheatsheet"` or Completion Offer)

Distill only what the user actually **built and earned** into a fast, reusable quick-reference—never dump raw chat logs or unverified theory.

### Default: `CHEATSHEET.md` (Markdown, at project root)
Include concise, scannable sections:
1. **Mission & Architecture Snapshot** — 3–5 bullets summarizing the built system and key invariants.
2. **Earned Patterns & Gotchas** — high-value code patterns, failure modes, and misconceptions corrected during the build (drawn from Learning Records).
3. **Verified CLI Commands** — the exact dev, build, test, lint, and framework commands the user ran, with one-line purpose notes.
4. **Canonical Glossary** — copied and refined from `## Earned Glossary`.
5. **Primary Sources** — copied from `## Curated Resources` (annotated links).

### Optional: `cheatsheet.html` (Only When Explicitly Requested)
When the user explicitly asks for HTML / printable output (e.g., `"export cheatsheet as html"`):
- Generate one self-contained, printable Tufte-style HTML file (`cheatsheet.html`) with clean typography, crisp code blocks, print CSS (`@media print`), and the exact same 5 sections above—zero external runtime dependencies.

---

## 4. Adaptive Toolbelt & Fading Scaffolding

Eliminate extraneous API-lookup friction (re-asking in chat) while preserving germane coding effort (transfer, assembly, and cold recall) by fading in-file references as the subskill climbs the 0–5 skill map:

| Subskill Level | In-File `TODO(human)` References | Local Primitives Card | Goal |
|---|---|---|---|
| **`0–1/5`** *(First encounter)* | Deep-linked verified official doc URLs (exact method/section anchors) + pointer to Active Milestone Toolbelt | **Yes** — 2–4 unfamiliar primitives with 3–5 line **parallel-domain** toy examples | Eliminate blank-page stall; require **transfer** from toy domain to real milestone |
| **`2/5`** *(Can follow along)* | Deep-linked verified official doc URLs + API names only | **No** | Build real-world official-docs reading muscle |
| **`3/5`** *(Can do with help)* | Contract-only `TODO(human)` (no URLs or API list; doc pointers wait for Rung 2) | **No** | Independent assembly from memory |
| **`4–5/5`, Spaced Review, Final Challenge** | **Cold retrieval** — failing test + behavioral spec only, zero URLs or hints | **No** | Prove durable **storage strength** without crutches |

### Rules for In-File Links & Parallel-Domain Cards
- **Tools, never assembly:** Link exact verified API/method docs right inside the `TODO(human)` comment block so the learner does not bounce back to chat for function names—never include the milestone's formula or step-by-step recipe.
- **Strict domain separation (`0–1/5` cards):** Every toy example must use an **unrelated domain, variable names, and data shapes** (e.g., masking negative entries in a dummy 2×2 grid for `masked_fill`, never attention or the active project's shapes). Copy-pasting it must not solve the milestone.
- **Where the `0–1/5` card lives:** In greenfield sandboxes, write it under `## Active Milestone Toolbelt` in `.socratic-builder.md` (linked via `# Ref: .socratic-builder.md#active-milestone-toolbelt` inside `TODO(human)`) and **delete it after Step C passes** so the state file stays lean. In existing codebases (zero tracking files), place the 3–5 line parallel card directly inside the Step A chat handoff instead.
- **Manual override:** `"scaffold more"` steps down one tier (more references/examples); `"scaffold less"` jumps straight to contract-only (`3/5` tier).
