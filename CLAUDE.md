# FingerMath Pro — CLAUDE.md

## What This Is

FingerMath Pro is a deliberately useless, over-engineered browser calculator for a "bad ideas"
hackathon. Built as a Three.js low-poly diorama, it forces users to manually count animated
finger-like forms while ALI (Artificial Lack of Intelligence) pretends to verify the answer
with theatrical incompetence.

**Current phase:** Pre-alpha / scaffolding. Nothing exists yet. First priority is a single-file
HTML prototype that proves the core joke works end-to-end.

**North star:** A polished, demo-ready, absurdly funny interactive experience that makes people
laugh while marveling at how much effort went into something this useless. Optimize for humor,
visual polish, and hackathon demo velocity above all else.

## How to Work in This Repo (Do Every Session)

1. Read `docs/PROJECT-STATE.md` — living source of truth
2. Skim `docs/DECISIONS.md` — don't re-litigate settled calls
3. Reference `docs/BRIEF.md` if design intent is needed
4. Do the work
5. Before ending: update PROJECT-STATE.md, append decisions to DECISIONS.md, add session log

## Working Agreements

- Depth over breadth. One perfect interaction beats three half-baked features.
- Evidence, not assertion. The joke lands through interaction, not copy. ALI doesn't say
  "I'm bad at math" — ALI says "Hmm... let me double-check that" and stalls for 8 seconds.
- Ask before large/irreversible actions (adding deps, restructuring, deleting WIP).
- Code is throwaway, the concept is everything. Hack fast, don't over-engineer a hackathon
  project. But the humor and timing must land perfectly.
- Single-file HTML for MVP. Only split into files when the single file becomes genuinely
  unwieldy.
- Branding is canonical: **FingTech Labs**, **ALI — Artificial Lack of Intelligence**.
- No real AI/ML. All ALI behavior is hard-coded absurdity dressed as AI uncertainty.

## Locked Decisions

| ID | Decision | See |
|----|----------|-----|
| —  | None yet | docs/DECISIONS.md |

## Repo Map

```
fingermath-pro/
├── CLAUDE.md                   ← You are here (session entry point)
├── README.md                   ← Public-facing project page
├── .gitignore
├── docs/
│   ├── PROJECT-STATE.md        ← Living source of truth
│   ├── DECISIONS.md            ← Append-only decision log
│   ├── BRIEF.md                ← Distilled concept + design references
│   └── sessions/               ← Per-session logs
├── src/
│   └── index.html              ← Main prototype (single-file MVP)
├── assets/
│   └── refs/                   ← Design reference images
└── future/                     ← Notes on post-MVP ideas (voice, etc.)
```
