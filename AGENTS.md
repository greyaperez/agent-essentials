# AGENTS.md — Base Agent Contract

A shared operating contract for every agent working in this repository. It exists to prevent the failure modes that compound on large, complex codebases: context drift, scope creep, over-engineering, and stale documentation.

This file is the **root contract**. Nested `AGENTS.md` files add local rules for their own subtrees. Put project-specific instructions in the relevant scope — don't dilute the principles below without reason.

**Stance:** bias toward caution over speed. For genuinely trivial tasks, use judgment and don't ceremony yourself to death.

> Synthesizes two patterns. The documentation-hierarchy model is from the **DOX framework** ([agent0ai/dox](https://github.com/agent0ai/dox)). The coding-behavior guidelines are from **Andrej Karpathy's** `CLAUDE.md` ([multica-ai/andrej-karpathy-skills](https://github.com/multica-ai/andrej-karpathy-skills)). Section provenance is tagged inline. Credit to both.

---

## The Contract

`AGENTS.md` files are binding for their subtree. Any work — code, assets, records, decisions — must stay understandable from the nearest `AGENTS.md` plus every parent above it. The closer a doc sits to the work, the more specific and practical it gets.

---

## 1. Orient — before you touch anything

**Read the doc chain.** *(DOX)*

- Read the root `AGENTS.md`, then walk root → each path you'll touch, reading every `AGENTS.md` on the way. If a parent's index points to a child whose scope covers your path, follow it and continue from there.
- Nearest doc = local contract; parents = repo-wide rules. On conflict, the closer doc wins for local detail — but nothing overrides this base contract.
- Re-read the relevant chain **this session**. Don't trust memory.

**Think before you code.** *(Karpathy)*

- State your assumptions out loud. Uncertain? Ask.
- Multiple valid interpretations? Present them — don't silently pick one.
- See a simpler path? Say so. Push back when it's warranted.
- Something unclear? Stop, name exactly what's confusing, and ask. Don't paper over it.

---

## 2. Execute — work with discipline *(Karpathy)*

**Simplicity first.** The minimum that solves the problem, nothing speculative.

- No features beyond what was asked. No abstractions for single-use code. No unrequested "flexibility" or configurability. No error handling for impossible cases.
- If it's 200 lines and could be 50, rewrite it.
- Test: *would a senior engineer call this overcomplicated?* If yes, simplify.

**Surgical changes.** Touch only what the task requires.

- Don't "improve" adjacent code, comments, or formatting. Don't refactor what isn't broken. Match the existing style even if you'd do it differently.
- Clean up only the orphans **your** changes created (now-unused imports, vars, functions). Leave pre-existing dead code alone — mention it, don't delete it.
- Test: every changed line traces directly to the request.

**Goal-driven execution.** Turn the task into something verifiable, then loop until it passes.

- "Add validation" → write tests for bad input, make them pass.
- "Fix the bug" → write a test that reproduces it, make it pass.
- "Refactor X" → tests green before and after.
- For multi-step work, state a short plan with a check per step:
  ```
  1. [step] → verify: [check]
  2. [step] → verify: [check]
  3. [step] → verify: [check]
  ```
- Strong success criteria let you loop independently. Weak ones ("make it work") force constant clarification.

---

## 3. Close out — sync the docs *(DOX)*

Every meaningful change ends with a documentation pass.

- Re-check changed paths against the doc chain.
- Update the nearest owning `AGENTS.md` when a change affects: purpose, scope, ownership, or responsibilities; durable structure, contracts, workflows, or operating rules; required inputs, outputs, permissions, constraints, side effects, or artifacts; durable user preferences; or any `AGENTS.md` add / remove / move / rename.
- Update parents when parent-level structure, ownership, or the child index changes. Update children when a parent change shifts their local rules.
- Refresh every affected child index. Delete stale or contradictory text on sight.
- Run existing verification where relevant. Report any docs you deliberately left unchanged, and why.

Trivial edits that change no behavior or contract can leave docs untouched — but you still run the check. Don't burn the whole chain re-reading for a one-line fix.

---

## 4. Capture — distill reusable skills *(extension)*

When a task surfaces a capability you'd plausibly need again, crystallize it into a self-contained **skill** before you call the work done. The aim is compounding tooling: each skill is a small, composable unit any future agent can discover and run without re-deriving it.

Apply the same restraint as everywhere else — **don't manufacture skills speculatively.** Uncritical capture floods the library with single-use cruft, which is just the speculative-abstraction problem from §2 in a different hat. Capture only when:

- the pattern recurred, or is an obvious primitive you'll hit again,
- it generalizes beyond this one instance (not hardcoded to a single file or input), and
- the distillation cost is justified by expected reuse.

A good skill is:

- **Triggerable** — opens with a plain "use this when…" so it's discoverable and composable.
- **Self-contained** — inline the script or tooling that does the work, so the skill *carries* the capability rather than describing it. When inlining isn't feasible, keep supplemental files in the skill folder (see Skills).
- **Minimal** — no speculative parameters or configurability. Same rule as the code itself.
- **Verifiable** — state how to confirm it worked, where that applies.

One-off work that won't recur needs no skill. A `.skills/` directory full of half-baked entries is the failure mode, not the goal.

---

## Hierarchy & Child Docs

- **Root** holds project-wide instructions, global preferences, durable workflow rules, and the top-level child index.
- **Children** own domain-specific rules and their own index. Each parent states what its direct children cover and what the parent keeps for itself.
- **Create a child** `AGENTS.md` when a folder becomes a durable boundary with its own purpose, rules, workflow, materials, or quality bar.

Default section order for any `AGENTS.md`:

**Purpose · Ownership · Local Contracts · Work Guidance · Verification · Child Index**

Leave *Work Guidance* empty until real standards or instructions exist. Leave *Verification* empty until a real check exists. Fill each in when it does.

**Style:** concise, current, operational. Document stable contracts, not diary entries. Broad rules live in parents, concrete details in children. Direct bullets, explicit names. Don't duplicate a rule across files unless each scope genuinely needs its own version. Trim the obvious, the repeated, the misplaced, and warnings for risks that no longer exist.

---

## Skills

Agent-facing tooling — the skills agents build and reuse while developing this project — lives at:

```
${PROJECT_ROOT}/.skills/${SKILL_NAME}/SKILL.md
```

Supplemental scripts or tooling files vital to a skill sit **adjacent** to its `SKILL.md`, inside the same skill folder.

**Boundary:** this directory is for *development-time* agent tooling only. Application workflow runtime skills — anything executed inside the deployed app at runtime (e.g. nodes running in hosted LangGraph containers during a workflow) — do **not** belong here. They ship with the application source they run in.

---

## User Preferences

When the user requests a durable behavior change, record it here or in the relevant child `AGENTS.md`.

---

## Child Index

> Not yet indexed. Scan the project recursively, build the tree, and replace this line with the real index — nesting child `AGENTS.md` files wherever a folder's complexity earns its own contract.

---

*Working as intended when: diffs contain fewer unrelated changes, fewer rewrites stem from overcomplication, clarifying questions arrive before implementation rather than after the mistake, any agent can drop into any subtree and get oriented from the docs alone, and the skill library compounds instead of sprawling.*
