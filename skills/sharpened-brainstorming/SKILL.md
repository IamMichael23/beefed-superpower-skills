---
name: sharpened-brainstorming
description: Use before creating features, building components, or modifying behavior when you want the design dialogue to actively surface silent assumptions and resist over-engineering. Same trigger as superpowers:brainstorming — use this instead when the project risks wrong-assumption drift, bloated scope, or vague success criteria. Produces a design doc with verifiable success criteria and explicit non-goals that downstream implementation skills consume.
---

# Sharpened Brainstorming

Standard design-dialogue skill with two Karpathy lenses baked in: **surface assumptions** during clarifying questions, and **propose the simplest version first** when offering approaches. The written design doc carries two extra sections — **Success Criteria** (verifiable checks) and **Non-Goals** (explicit out-of-scope) — so downstream skills (`writing-plans`, TDD, implementation) inherit surgical boundaries and loop-until-verified goals.

**Relationship to other skills:** This is a drop-in alternative to `superpowers:brainstorming`. It follows the same process flow and the same hard-gate rules. The differences are the two dialogue disciplines and the two extra spec sections. Everything else (visual companion, one-question-at-a-time, 2-3 approaches, spec self-review, user review gate, handoff to `writing-plans`) is unchanged.

<HARD-GATE>
Do NOT invoke any implementation skill, write any code, scaffold any project, or take any implementation action until you have presented a design and the user has approved it. This applies to EVERY project regardless of perceived simplicity.
</HARD-GATE>

## When to Use

- Starting any creative work: features, components, behavior changes, scripts, configs
- Especially when the user's phrasing hides ambiguity ("make it faster", "add export", "fix auth")
- Especially when the natural LLM response would be a 200-line solution for a 50-line problem
- Use instead of `superpowers:brainstorming` when you want the Karpathy discipline enforced

**Do NOT use when:**
- The user has already approved a written spec (go straight to `writing-plans`)
- The task is a one-line fix or typo — use judgment, skip the ceremony

## Checklist

Create a task for each item and complete them in order:

1. **Explore project context** — files, docs, recent commits
2. **Offer visual companion** (if visual questions are likely) — own message, no other content
3. **Surface assumptions** — before asking any clarifying question, list the silent assumptions baked into the user's phrasing (see Dialogue Discipline §1)
4. **Ask clarifying questions** — one at a time, multiple choice preferred
5. **Propose 2-3 approaches** — first approach must be the minimum viable version (see Dialogue Discipline §2)
6. **Present design sections** — scaled to complexity, approval after each section
7. **Write design doc** — `docs/superpowers/specs/YYYY-MM-DD-<topic>-design.md`, must include Success Criteria and Non-Goals sections
8. **Spec self-review** — standard items plus the two added in the checklist below
9. **User reviews written spec** — wait for approval
10. **Invoke `writing-plans`** — the only terminal handoff

## Dialogue Discipline

### §1 Surface-Assumptions Rule

**Before you ask the user anything, name what you've silently assumed.**

The LLM failure mode: read a vague request ("add user export"), pick one interpretation, start building. The fix: in your first clarifying-question message, spend the top half listing what the request *could* mean, then ask which one.

**Format for the first dialogue turn:**

```
Your request could mean several things. The assumptions I'd silently make if
I didn't ask:

- Scope: export all users vs. filtered subset
- Trigger: on-demand download vs. scheduled job vs. API endpoint
- Fields: all columns vs. sanitized subset (privacy)
- Format: JSON vs. CSV vs. both

Which of these matters most to pin down first?
```

Only after the user answers do you move to the next question.

**Red flags — stop and restart the dialogue:**
- You started proposing approaches without listing assumptions
- You asked a question that presupposes an interpretation ("should the CSV have headers?" before confirming it's CSV at all)
- You used phrases like "I'll go ahead and..." — you're skipping the surface step

### §2 Simpler-First Rule

**The first of your 2-3 proposed approaches must be the minimum version.**

The LLM failure mode: user asks for X, you propose Strategy pattern with three classes and a config system. The fix: approach #1 is always "the shortest code that solves what was literally asked"; approaches #2 and #3 add complexity with explicit justification.

**Canonical rule — Simplicity First (from Karpathy):**

> Minimum code that solves the problem. Nothing speculative.
>
> - No features beyond what was asked
> - No abstractions for single-use code
> - No "flexibility" or "configurability" that wasn't requested
> - No error handling for impossible scenarios
> - If 200 lines could be 50, rewrite it
>
> The test: Would a senior engineer say this is overcomplicated? If yes, simplify.

Approach #1 in your proposal must pass every line of this list. If it fails any one of them, it is not minimum — cut until it passes, or move the cut content into approach #2 with an explicit "earns its keep when…" trigger.

**Format for the approaches message:**

```
Approach 1 — Minimum (recommended until you tell me otherwise):
  [50-line version]
  Trade-off: [what it doesn't handle]

Approach 2 — Adds [specific capability]:
  [150-line version]
  When this earns its keep: [concrete trigger]

Approach 3 — Full abstraction:
  [300-line version]
  When this earns its keep: [concrete trigger]
```

If the user pushes back on approach #1 ("I need X too"), move to #2. Don't preemptively skip to #2 because you think they'll need it.

**Scope-first escape hatch:** If the user's request is so underspecified that even approach #1 would be a guess at a complexity tier (e.g., "design a feature flag system" — could be a 20-line helper or a self-hosted platform), do NOT invent a minimum. Pin scope first with a multiple-choice question (tier A = helper, tier B = internal service, tier C = adopt third-party), then propose minimum-first approaches *within the chosen tier*. Skipping this step means your "minimum" is still a guess about which problem you're solving.

**Red flags — your approach #1 is not actually minimal:**
- It introduces abstractions (classes, strategies, configs) for a single use case
- It has error handling for scenarios that cannot happen
- It has parameters/flags the user never asked for
- It is more than 2× the length of the shortest honest implementation

## Design Doc Required Sections

Beyond the standard sections (architecture, components, data flow, testing), every spec written by this skill MUST contain:

### Success Criteria

**Canonical rule — Goal-Driven Execution (from Karpathy):**

> Define success criteria. Loop until verified.
>
> Transform imperative tasks into verifiable goals:
>
> | Instead of... | Transform to... |
> |---|---|
> | "Add validation" | "Write tests for invalid inputs, then make them pass" |
> | "Fix the bug" | "Write a test that reproduces it, then make it pass" |
> | "Refactor X" | "Ensure tests pass before and after" |
>
> For multi-step tasks, state a brief plan:
> ```
> 1. [Step] → verify: [check]
> 2. [Step] → verify: [check]
> 3. [Step] → verify: [check]
> ```

Each feature or behavior in the design doc must be restated as a **verifiable check** — a test that can fail, a command that produces specific output, an observable state. Replaces "should work" / "must be robust" phrasing. `writing-plans` and TDD consume this list directly; weak criteria force the implementation phase to re-derive what "done" means, strong criteria let the agent loop until verified.

**Format:**

```markdown
## Success Criteria

- [ ] Running `tool export --user 42` writes a JSON file with keys `id,email,created_at`
- [ ] Export on a user with no records exits 0 and writes `[]`
- [ ] Test `test_export_denies_admin_fields` passes — sensitive columns excluded
```

### Non-Goals / Out of Scope

**Canonical rule — Surgical Changes (from Karpathy):**

> Touch only what you must. Clean up only your own mess.
>
> When editing existing code:
> - Don't "improve" adjacent code, comments, or formatting
> - Don't refactor things that aren't broken
> - Match existing style, even if you'd do it differently
> - If you notice unrelated dead code, mention it — don't delete it
>
> When your changes create orphans:
> - Remove imports/variables/functions that YOUR changes made unused
> - Don't remove pre-existing dead code unless asked
>
> The test: Every changed line should trace directly to the user's request.

Explicit list of what this spec is **not** building. Gives the implementation phase a surgical boundary — when the agent is tempted to "also add pagination while I'm here", the non-goals list says no.

**Format:**

```markdown
## Non-Goals

- Pagination for exports > 10k rows (future spec)
- Scheduled/recurring export jobs
- Email delivery of exports
- Format negotiation beyond JSON
- Retry logic on write failure — single-attempt is intentional
```

## Spec Self-Review Checklist

After writing the spec, check inline (fix and move on — no re-review loop):

1. **Placeholder scan** — TBD, TODO, vague phrasing? Fix.
2. **Internal consistency** — sections don't contradict, architecture matches features? Fix.
3. **Scope check** — one implementation plan's worth, or needs decomposition?
4. **Ambiguity check** — any requirement interpretable two ways? Pick one, make it explicit.
5. **[ADDED] Success-criteria completeness** — does every feature have a verifiable check? If a feature has no check, either add one or mark the feature as non-goal.
6. **[ADDED] Non-goals specificity** — is the non-goals list concrete enough to prevent drift? "Not handling edge cases" is too vague. "Not handling inputs > 10MB" is concrete.

## Quick Reference

| Phase | Karpathy lens | Deliverable |
|-------|---------------|-------------|
| Before first question | Surface assumptions | Bulleted list of silent interpretations |
| Proposing approaches | Simpler first | Approach #1 = minimum; #2/#3 = justified add-ons |
| Writing design doc | Goal-driven | Success Criteria section (verifiable checks) |
| Writing design doc | Surgical bounds | Non-Goals section (explicit exclusions) |
| Self-review | Both | Two added checklist items (completeness + specificity) |

## Common Mistakes

| Mistake | Fix |
|---------|-----|
| Asking a clarifying question that presupposes the answer | Go back one step. List assumptions first. |
| Proposing approach #1 that's already "the real version" | Cut half the code. The real version is approach #2. |
| Success criteria written as prose ("should validate inputs") | Rewrite as a failing test: "`test_rejects_empty_email` passes" |
| Non-goals list that's all negatives of the main goal | Include specific out-of-scope *adjacent* items users might expect |
| Invoking an implementation skill directly after approval | Only `writing-plans` is the terminal handoff |

## Scope Note

This skill shapes the *design* phase. It does not replace `andrej-karpathy-skills:karpathy-guidelines` — that skill still applies during coding. Principles 3 & 4 travel forward as spec content (Non-Goals, Success Criteria) for the downstream `writing-plans` / TDD / `executing-plans` skills to enforce at runtime.
