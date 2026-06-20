# AI Executive Assistant

> A personal AI assistant platform built on Claude Code: task-specific "skills" with persistent memory, MCP tool integrations, and an eval-driven development loop that keeps the system from drifting as it grows.

**This is an architecture reference, not a redistributable project.** The live system is wired to my own accounts and file system, so this repo documents *how it is built* rather than shipping a runnable copy. It is the public, sanitized companion to a private working system.

---

## The idea

Most "AI assistant" projects are a single prompt. This one is a platform: ~25 capabilities, each a versioned **skill** with its own evaluation suite, that I direct through natural-language slash commands. The thesis behind it is simple — the engineering role that thrives directs AI rather than competes with it, so I built the system I wanted to direct.

The interesting part is not the individual skills. It is the **meta-layer**: every capability is graded, latent-bug-hunted, and regression-tracked on a schedule, so the platform improves measurably instead of rotting the moment I stop hand-checking it.

---

## What makes it more than a prompt

### 1. Eval-driven development (the core idea)

By around the tenth skill, I was breaking things faster than I noticed. So I stopped and built evals. Every skill now has:

- **Assertion-based grading** — a `grading.json` per eval iteration scores the skill's behavior against explicit expectations, not vibes.
- **Latent-bug hunting on green runs** — an autoresearch loop that keeps probing for failure modes *even when the suite is 100% passing*, because "all green" is exactly when regressions hide.
- **Finding triage** — discovered issues are classified into `surgical-safe`, `structural-skip`, and `ambiguous-ask` buckets *before* any skill file is edited, so fixes never quietly expand scope.
- **An external truth signal** — an outcomes log records every eval run with a "regression within 30 days?" column that auto-flips via a sibling script. It is independent ground truth that catches eval-grader drift the grader itself cannot see.

Full write-up: [docs/eval-driven-development.md](docs/eval-driven-development.md).

### 2. A skill is a unit, not a script

```
slash command  ──▶  SKILL.md (orchestration prose)
                       │
                       ├─ reads state files (planner, context, logs)
                       ├─ optionally dispatches a sub-agent
                       ├─ writes results back to state
                       └─ returns structured output (tables / drafts / action lists)
                                  │
                       eval loop ─┘  grades the skill against assertion files
                                     and appends to the long-running outcomes ledger
```

A skill is orchestration prose plus its evals plus its state contract. That separation is what makes 25 of them maintainable.

### 3. Persistent, structured memory

A project memory directory holds dozens of small `feedback_*.md` files, each capturing one preference, anti-pattern, or correction with consistent frontmatter. Memory survives context compaction, and new feedback is written automatically when a pattern repeats. A directory of small structured files beats stuffing everything into one notes blob — it stays searchable and mergeable.

### 4. Cost-aware sub-agent routing

Work is routed to the cheapest capable model: a fast model for mechanical read/label operations, a mid-tier model for batch work, and the top-tier model reserved for planning. Numeric batch targets hit a pre-flight token estimate against the remaining context window, so a long run either finishes cleanly or splits into sessions instead of stalling at 90%.

---

## Architecture

```
.claude/
├── skills/   # task-specific skills, each a SKILL.md orchestration file
├── evals/    # per-skill eval iterations, findings, and benchmark files
└── rules/    # always-on rules: style, token budget, edit discipline
context/      # planner, goals, current priorities (human-editable markdown)
data/         # per-skill outcomes log + learning artifacts
scripts/      # Python tooling + unit tests (eval status, regression auto-flip)
sessions/     # session-summary log
decisions/    # ADR-style decision log
```

State lives in version-controlled markdown and JSON: human-editable, diffable, and replayable. The skill loop reads state, orchestrates Claude (with an optional sub-agent), writes back, and surfaces structured output; the eval loop tests each skill and appends to the outcomes ledger.

---

## Selected skills

A representative slice (the full system has around 25):

| Skill | What it does |
|-------|--------------|
| `/briefing` | Morning summary across calendar, email, and planner |
| `/planner` | Tracks recurring commitments and upcoming deadlines |
| `/evals` | The meta-skill: grades a skill's current iteration and latent-hunts for bugs |
| `/study` | Multi-month learning topics with an active-recall protocol |
| `/research` | Produces structured one-off research memos |

The rest span daily-briefing, planning, research, and self-evaluation workflows.

---

## Engineering discipline (the rules layer)

Ten always-on rules enforce the boring invariants that keep a 25-skill system coherent:

- **Surgical edits.** Read before editing; match existing patterns; never regenerate a whole file as "cleanup."
- **Token budget is first-class.** Batch operations pre-estimate cost so they never silently stall.
- **Voice discipline.** Style rules keep deliverables sounding like me, not like a default model.
- **Approve-before-send.** Any outbound action is drafted for review, never sent autonomously.

---

## What I learned

- **Prompt engineering at this scale is invariant enforcement, not clever wording.** Static-analysis evals against skill prose catch most regressions; dynamic evals catch the rest.
- **Memory works best when it is structured** — many small files with consistent frontmatter, not one growing notes file.
- **Token budget has to be a first-class rule**, or long batch runs stall partway through every time.
- **The hardest skill to write is the meta-skill.** `/evals` has to mutate *other* skills without mutating itself, and refuse "improvements" that violate the surgical-edit guardrails.

---

## Tech

Claude Code as the runtime (skills + memory + MCP plugins), Python 3.11 for the script and tooling layer, MCP integrations for email, calendar, and library-doc lookup, and a custom per-skill eval harness with a 30-day regression ledger. State is plain markdown and JSON in git.

---

*Built by [Zaid Malick](https://github.com/ZMalick) — AI Engineer / Forward Deployed Engineer.*
