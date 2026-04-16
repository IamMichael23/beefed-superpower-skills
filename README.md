# Beefed Super Power

A Claude Code skill that combines **[superpowers:brainstorming](https://github.com/anthropics/superpowers)** with the four principles from **[andrej-karpathy-skills](https://github.com/forrestchang/andrej-karpathy-skills)** to produce design dialogues that actively surface silent assumptions and resist over-engineering.

## What It Is

`sharpened-brainstorming` is a drop-in alternative to `superpowers:brainstorming`. It follows the same process flow (explore → clarify → propose approaches → design doc → handoff to `writing-plans`), but adds two disciplines during the dialogue and two required sections in the design doc.

### What changes during the dialogue

| Karpathy lens | How it shows up |
|---|---|
| **Think Before Coding** (surface assumptions) | Before asking any clarifying question, list the silent interpretations of the user's phrasing. "Your request could mean X, Y, or Z — which matters most?" |
| **Simplicity First** | The first of your 2-3 proposed approaches must be the minimum viable version. Approach #2 and #3 add complexity with an explicit "earns its keep when…" trigger. |

### What changes in the design doc

| Karpathy lens | New required section |
|---|---|
| **Goal-Driven Execution** | **Success Criteria** — each feature restated as a verifiable check (testable, observable, falsifiable), not "should work" prose. |
| **Surgical Changes** | **Non-Goals / Out of Scope** — explicit list of what the spec is *not* building, so the implementation phase has surgical boundaries. |

## Why

Both parent skills are good individually. The failure mode is that `superpowers:brainstorming` on its own doesn't forcefully catch LLM drift toward silent assumption-making and speculative over-engineering, and `karpathy-guidelines` on its own only applies during the coding phase — by then, the design has already committed to whatever the LLM assumed.

This skill moves the Karpathy discipline *upstream* into the design phase, so the resulting spec is structurally resistant to scope drift, vague acceptance criteria, and premature abstraction.

## Evidence It Works

Tested with RED-GREEN-REFACTOR (TDD for skills):

- **RED** — baseline subagent, no skill, asked to design a feature flag system. Silently assumed "user groups" meant attribute-based segments, proposed a rules engine as "minimal" (it wasn't), stated no verifiable success criteria, listed no non-goals.
- **GREEN** — same task with this skill injected. Surfaced 9 assumption dimensions (scope, storage, cadence, consistency, observability, team model, existing stack…), asked a single multiple-choice scope question, preserved the hard-gate, signaled the upcoming Success Criteria / Non-Goals sections.

All four failure modes from RED were corrected in GREEN.

## Installation

### Claude Code (personal skill)

```bash
# Clone into your personal skills directory
git clone https://github.com/<your-user>/beefed-super-power.git
cp -r beefed-super-power/skills/sharpened-brainstorming ~/.claude/skills/
```

The skill auto-registers. Invoke via the Skill tool or when a brainstorming trigger fires.

### Usage

When starting any creative work (features, components, behavior changes), invoke `sharpened-brainstorming` instead of `superpowers:brainstorming`:

- `/sharpened-brainstorming` (if exposed as slash command)
- Or via the Skill tool: `Skill(name: "sharpened-brainstorming")`

## When NOT to Use

- The user has already approved a written spec — go straight to `writing-plans`
- The task is a one-line fix or typo — skip the ceremony
- You're in mid-implementation and need a code-phase guardrail — use `andrej-karpathy-skills:karpathy-guidelines` instead

## Relationship to Parent Skills

This skill does **not** replace either parent. It combines their best bits at the design-phase boundary:

- `superpowers:brainstorming` — still valid for design dialogues where Karpathy discipline isn't needed
- `andrej-karpathy-skills:karpathy-guidelines` — still valid for the coding/refactoring phase that comes *after* this skill's design doc is written

## Structure

```
beefed-super-power/
├── README.md
└── skills/
    └── sharpened-brainstorming/
        └── SKILL.md
```

## Credits

- Design-dialogue flow from [superpowers:brainstorming](https://github.com/anthropics/superpowers)
- Four principles from [andrej-karpathy-skills](https://github.com/forrestchang/andrej-karpathy-skills) by Forrest Chang, based on [Andrej Karpathy's observations](https://x.com/karpathy/status/2015883857489522876) on LLM coding pitfalls

## License

MIT
