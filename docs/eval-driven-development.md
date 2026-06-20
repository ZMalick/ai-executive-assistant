# Eval-Driven Development for an Agent Platform

How I keep a ~25-skill AI assistant from silently rotting as it grows. This is the part of the project I am most proud of, and the part that transfers directly to production LLM systems.

## The problem

A single AI skill is easy to eyeball. Ten skills is not. By the time the platform had around ten capabilities, I was introducing regressions faster than manual review could catch them: a wording change to one skill's orchestration prose would quietly break an assumption another skill depended on, and I would not notice until I used it days later.

The usual answer is "write tests." But LLM skills are not deterministic functions. The same prompt can produce different valid outputs, and the failure modes are fuzzy (wrong tone, dropped step, hallucinated field) rather than a thrown exception. So the eval layer had to grade *behavior against intent*, not match exact strings.

## The loop

Each skill has a numbered iteration directory with its own evaluation suite. A run does four things:

### 1. Assertion-based grading

A `grading.json` defines what "correct" means for the skill: required output sections, fields that must be grounded in state, actions that must be drafted-not-sent, formatting invariants. The grader scores a run against those assertions and aggregates into a benchmark. This is the deterministic floor — it catches the obvious breakage.

### 2. Latent-bug hunting on green runs

The interesting failures survive a green suite. So after grading passes, an **autoresearch loop** keeps probing: it generates adversarial inputs and edge cases the assertion set did not anticipate, looking for behavior that is technically passing but actually wrong. The rule I had to internalize: *100% green is when you should look hardest*, because a clean suite means your assertions have stopped finding things, not that the bugs are gone.

### 3. Finding triage before any edit

Every finding is classified before a single skill file is touched:

- **surgical-safe** — a fix that is local, well-understood, and cannot expand scope. Apply it.
- **structural-skip** — a real issue whose fix would require restructuring. Log it, do not patch around it.
- **ambiguous-ask** — unclear whether it is a bug or intended. Surface it to me instead of guessing.

This triage is what stops the eval loop from turning into uncontrolled self-modification. A finding does not earn an edit; only a *surgical-safe* finding does.

### 4. An external truth signal

The grader can drift. If I tune the grader and the skill together, both can converge on a comfortable wrong answer. So there is a separate, long-running outcomes log: every eval run is recorded with a "regression within the next 30 days?" column that a sibling script auto-flips when a later run on the same skill regresses.

That column is ground truth the grader cannot influence. If skills keep passing evals but the 30-day regression rate climbs, the *evals* are the problem, not the skills. It is the closest thing I have to a holdout set for a system that grades itself.

## The meta-skill problem

The hardest skill to build is the one that evaluates and edits the others (`/evals`). It has three constraints that fight each other:

1. It must be able to **mutate other skills** (apply surgical-safe fixes).
2. It must **not mutate itself** in the same run (no self-rewriting mid-evaluation).
3. It must **refuse "improvements"** that violate the surgical-edit guardrails, even when they look like obvious wins — because an "obvious win" that restructures a file is exactly the kind of change that introduces the regressions the loop exists to prevent.

Getting a skill to decline a change it is capable of making, on principle, was the single hardest piece of prompt and guardrail design in the project.

## Why this transfers

This is the same shape as evaluating any production LLM feature:

- Assertions are your unit tests.
- Adversarial latent-hunting is your fuzzing.
- Finding triage is your change-control policy.
- The external outcomes log is your holdout metric that catches eval overfitting.

The lesson that generalizes: **for LLM systems, the evaluation harness is the product as much as the prompts are.** Without it you are not engineering, you are vibe-checking.
