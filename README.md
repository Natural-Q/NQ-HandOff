<div align="center">

# Handoff

**An AI skill that keeps your project's docs and memory from quietly rotting — so the next session picks up exactly where this one left off.**

An AI coding skill: the model's editorial judgment, not a fixed script.

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)

**English** | [简体中文](README.zh-CN.md)

</div>

---

## The problem it solves

When you work with an AI across many sessions, code can be rewritten anytime — but **docs and memory are the only bridge between sessions and between agents.** They rot quietly:

- Memory holds a fact that's been true for weeks... except it isn't anymore. The next session decides based on a false premise.
- Docs are missing or chaotic. Whoever picks it up (human *or* AI) wastes hours figuring out what this project even is.
- A historical *snapshot* doc (a review, a retro, a health check) gets "tidied up" — and the original record of that moment is gone forever.
- One sync touch 20 files. The cost of you reviewing all that explodes.

**Handoff** is an end-of-session knowledge cleanup skill. It treats itself as an **editor, not a stenographer** — reviewing the whole picture, merging duplicates, fixing stale facts, deleting the obsolete, and keeping the knowledge base clean enough for a clean handoff.

Crucially, it knows when *not* to tidy. Its signature idea is a **reverse dimension**: it watches for over-cleanup, which is more insidious than no cleanup at all.

## ✨ Features at a glance

- 🧭 **Two-layer doc system** — user-facing docs (OVERVIEW / KANBAN / CHANGELOG / HANDOVER) kept separate from AI-facing docs (CLAUDE.md / docs / AGENTS / README). Each written for its real audience.
- 📸 **Snapshot vs. living docs** — historical snapshots (retros, reviews, `YYYY-MM-DD-*.md`) are **never edited**, only annotated. Living docs evolve with the code.
- 📏 **Project-size tiers** — ≤5 / 6–20 / 21+ files get *different* depth. A 3-file side project isn't run through the full pipeline; a large repo's core 4 are always touched and the rest sampled.
- 🛑 **Over-tidy checkpoint** — the most valuable reverse idea. When a change set crosses a threshold, it lists the plan and asks for confirmation *before* touching anything. Cleanup that asks permission beats cleanup that floods you.
- 🔗 **Cross-check table** — edit the README → must re-check CHANGELOG/HANDOVER; change a port → check all four user docs + CLAUDE.md + HANDOVER. No ripple left behind.
- 🧠 **3-question memory heuristic** — before creating any memory: *cross-session needed? inferable from code? duplicate of an existing one?* One "no" → skip.
- 📋 **Full document templates** — OBSIDIAN-Kanban-format board, CHANGELOG with archive rules, and more.

## Why a skill, not a script?

A script can't judge what to keep and what to cut. **This is the model's editorial judgment plus a structured workflow.**

- A file named `2026-03-12-api-review.md` → the model knows it's a snapshot, annotates it, doesn't rewrite it.
- A memory that says "the project uses FastAPI" → the model sees `main.py` and knows this is inferable, so it doesn't create a memory for it.
- A change that touches 15 files → the model counts, hits the threshold, and pauses to confirm scope with you.

A fixed linter can't do any of that. An AI with this skill can.

## The original contributions

This skill is a **heavy refactor** built on the excellent [neat-freak](https://github.com/kkkkhazix/khazix-skills) idea. The shared DNA (skill name, "editor not stenographer" framing, inventory → identify → edit → self-check → summary shape) is kept on purpose. What's genuinely new:

| What | Original neat-freak | Handoff |
|---|---|---|
| Two-layer doc system (user / AI) | ❌ single `docs/` layer | ✅ |
| Snapshot vs. living doc distinction | ❌ | ✅ |
| Project-size tiers (small / mid / large) | ❌ one-size-fits-all | ✅ |
| **Over-tidy checkpoint** (the most valuable reverse idea) | ❌ | ✅ |
| Cross-check table (edit A → must check B) | ❌ | ✅ |
| Obsidian-Kanban-format board | ❌ | ✅ |
| 3-question memory heuristic | ❌ | ✅ |
| Full document templates | ❌ | ✅ |

What was dropped: cross-platform support (Codex/OpenCode), a "graduate/promote" memory-to-docs mechanism, CLAUDE.md ≤300-line size caps (Handoff pushes harder, ~100 lines), and a `references/` subfolder. Handoff is focused on Claude Code / ZCode.

## Quick start

This is a **Claude Code / ZCode skill**. Drop the `NQ-HandOff` folder into your skills directory, then at the end of a session tell your AI:

> "sync up" / "tidy up docs" / "handoff" / "收尾" / "整理一下" / "同步一下"

The skill triggers, the AI inventories your docs + memory, and reconciles them against what actually happened.

### Skill layout

```
NQ-HandOff/
├── SKILL.md          ← the skill's brain: trigger description + full editorial workflow
├── LICENSE
└── README.md
```

It's intentionally a single prompt (`SKILL.md`). The whole workflow — the six-step process, the reverse dimension, the templates, the self-check — lives there.

## The six-step process

1. **Inventory + size the project** — `ls` everything, then bucket by `.md` count (small ≤5 / mid 6–20 / large 21+). Don't trust impressions; enumerate mechanically.
2. **Fill in missing docs** — create the core files from templates if they don't exist.
3. **Identify what needs updating** — stale, missing, conflicting, redundant; relative time ("today") → absolute date.
4. **Actually edit** — but run the **over-tidy checkpoint** first if the change set is large. Then edit in order: human-facing first, AI-facing last.
5. **Self-check** — a checklist including "snapshot docs untouched, only annotated", "no relative time left", "every linked memory exists".
6. **Change summary** — a concise report of what was created, updated, deleted, annotated, and anything left for the user to decide.

## Limitations

- **Single-language workflow text** — the editorial instructions are in Chinese (the author's working language); the framing/concepts are language-neutral.
- **Built for Claude Code / ZCode** — dropped the original's cross-platform support; other agents may need light adaptation.
- **Judgment, not enforcement** — like any skill, the model can still drift. The over-tidy checkpoint and self-check exist to catch it, but final review is yours.

## License

MIT — see [LICENSE](LICENSE).

## Acknowledgments

Built on the [neat-freak](https://github.com/kkkkhazix/khazix-skills) skill. Its core positioning — "you're a knowledge-base editor, not a stenographer" — is kept almost verbatim, and the basic process shape is inherited. Handoff adds the two-layer system, snapshot/living distinction, size tiers, and (most importantly) the over-tidy reverse dimension.
