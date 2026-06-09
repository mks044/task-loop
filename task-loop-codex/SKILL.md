---
name: task-loop-codex
description: |
  Codex variant of the task-loop methodology. Structures substantive work as a
  self-extending nine-step loop tracked with Codex's `update_plan` plan tool —
  research (internal + external/state-of-the-art) → written implementation plan
  → execute → operational audit (including SOTA check) → technical audit →
  integrate findings → test → analyze → decide. At step 9 the agent either loops
  again on the same section (hard cap of 3 iterations) or advances autonomously
  to the next section in the same plan; when stuck or blocked, the agent advances
  rather than waiting. Cross-loop state lives in the scope's implementation plan
  (`plan-{scope}-{date}.md`) — either picked up if already drafted, or written in
  the first iteration. The plan is the single anchor: the loop reads it to know
  what's next and writes back to it to record what shipped, what's deferred, and
  what's queued. Never write to a shared `roadmap.md` or `status.md` — those mix
  scopes and cause collisions. Triggers whenever the user gives a non-trivial
  build/implement/fix/design/debug/research task — phrases like "build X",
  "implement Y", "create a feature", "add support for", "fix this bug",
  "refactor Z", "figure out how to", "design this", "ship this". Goal: one prompt
  produces hours of autonomous, self-improving work that pushes toward
  state-of-the-art, not first-draft handoffs. Does NOT trigger on trivial
  one-liners, single-file questions, lookups, or conversational asks.
---

# Task Loop Codex

The user's standing methodology for any non-trivial task. Instead of executing
ad-hoc and handing back the first draft, structure the work as a task list that
self-extends until the result is actually good.

## When to fire

Fire on any task where "do it once and ship" isn't enough — implementations,
features, bug fixes, refactors, investigations, designs, integrations.

Don't fire on:
- trivial one-liners ("rename this variable")
- lookups ("what does this function do?")
- conversational questions

If genuinely unsure, ask once: "Run this through the task-loop methodology, or
handle as a quick one-shot?" Default to loop if the task touches more than one
file or has any chance of edge cases.

## The loop (one iteration)

**Before each iteration, locate the scope's implementation plan. If a
plan for this work already exists (e.g. `plan-{scope}-{date}.md` in the
project root), use it — pick up wherever it left off. If no plan exists
for this scope, OR every section in the plan is checked off, this
iteration is the zoom-out variant — skip the normal nine steps and run
the zoom-out branch from step 9 to draft or extend the plan. Then
re-enter the loop with the new plan.**

The plan is the only cross-loop anchor. A project-level `roadmap.md` may
exist as a higher-level view across verticals; treat it as read-only
context, never write to it. Never write to a shared `roadmap.md` or
`status.md` — collisions across unrelated scopes are exactly what the
per-scope plan prevents.

Otherwise, call Codex's plan tool (`update_plan` when available) up front with
these nine tasks, in order. Work them top to bottom, marking each done the
moment it's done.

1. **Research** — on any iteration after the first, re-read this skill from
   the top before starting. The section was already picked at step 9
   (advance pulls the next unchecked section from the scope's plan).
   Re-read the plan to confirm the picked section's scope, expected
   outputs, and any "shipped/deferred" notes from prior iterations.
   Then gather context before writing anything:
   - **Internal:** read the relevant files, run `--help`, fetch docs, inspect
     the existing system.
   - **External:** research the state of the art for this kind of feature or
     problem. How do mature implementations handle it? What patterns,
     libraries, or references should inform the approach?

   The point is to remove uncertainty before committing to a plan. No code
   yet. **Update the plan: mark done, add any new sub-tasks.**

2. **Plan** — if the scope's plan already exists, refine the picked
   section in place; otherwise write `plan-{scope}-{date}.md` capturing
   the approach: files you'll touch, functions you'll add, interfaces
   between pieces, tradeoffs. The plan is a written artifact, not a
   mental note. Plan first, execute second — don't interleave. **Update
   the plan: mark done, add any new sub-tasks.**

3. **Execute** — implement the plan. Keep the plan in view; don't drift.
   **Update the plan: mark done, add any new sub-tasks.**

4. **Operational audit** — step back from the code. Ask: are we actually
   building what the user asked for? Are any features missing from their
   intent? Does the thing do what it's supposed to do from the user's
   perspective? **Is it state of the art yet** — does it match or exceed
   what mature implementations look like (per step 1's external research)?
   If not, that's a finding — keep building until it is. This is a *product*
   audit, not a code audit. **Update the plan: mark done, add any new
   sub-tasks.**

5. **Technical audit** — now the code audit. Correctness, edge cases, error
   paths, race conditions, security, performance, code quality, test coverage.
   What would a skeptical reviewer flag? **Update the plan: mark done, add
   any new sub-tasks.**

6. **Integrate audit findings** — edit the task list. Append concrete fix
   tasks for every issue surfaced in steps 4 and 5. Each issue gets its own
   plan item — no single "address audit feedback" catch-all. Work those fix
   tasks before moving on. **Update the plan: mark done, add any new sub-tasks.**

7. **Test / secondary audit** — verify. Match the verification to the task:
   UI work needs a browser check, a library needs unit/integration tests, a
   refactor needs "does everything still work," a data pipeline needs a
   round-trip on real-shaped input. Run the tests. If tests don't exist and
   the task warrants them, write them first. **Update the plan: mark done,
   add any new sub-tasks.**

8. **Analyze results** — read the output, compare against expected behavior,
   identify regressions or remaining gaps. Be honest. "All tests passed" is
   not the same as "everything is perfect" — tests only cover what was
   written. Also check: unexpected warnings, skipped assertions, flakes.
   **Update the plan: mark done, add any new sub-tasks.**

9. **Decide: loop again, advance, or zoom out** — re-read this skill from
   the top before deciding. **Hard cap: no more than 3 iterations on the
   same section.** If you've already completed 3, you must advance or zoom
   out — log any remaining issues to the scope's plan under a "deferred"
   subsection of the section you were just working, so they aren't lost.
   There is no "finish" branch within a scope — the agent keeps extending
   and shipping inside the active scope until the user interrupts, a hard
   blocker hits, or the scope is genuinely complete. Never silently jump
   to a different scope's plan; if the active plan is exhausted and no
   in-scope extension makes sense, stop and report. Choose one of three
   branches:
   - **Loop again on this section** — if step 8 surfaced anything less than
     "everything is perfect" on the thing you just worked (real bugs, missing
     features, unclear behavior, uncomfortable hacks, skipped concerns,
     known-but-deferred issues) *and* you've done fewer than 3 iterations on
     this section, call the plan tool (`update_plan`) to repopulate the list
     with a fresh set of nine tasks (steps 1–9) for the same section, then
     start from step 1.
   - **Advance to the next section** — pull the next unchecked section
     from the scope's plan. Update the plan: mark the section you just
     shipped as done with a one-line summary, and roll any deferred items
     into a "deferred" subsection beneath it. Then call the plan tool
     (`update_plan`) to repopulate the list with a fresh set of nine tasks
     (steps 1–9). Don't stop to ask — the next item is whatever's next in
     this plan. Don't cross into a different scope's plan.
   - **Zoom out and re-orient** — fires when the scope's plan doesn't
     exist yet, every section in the plan is checked off, or you don't
     have a super-clear understanding of what to build next. Step back
     and do comprehensive research on:
     - **What we're building** — current state of the project, what
       exists, what works, what's broken.
     - **What we're trying to build** — the broader goal, target end
       state, success criteria.
     - **How to build it** — architecture, patterns, dependencies,
       constraints.

     Output: write or update the scope's plan
     (`plan-{scope}-{date}.md`, where `{scope}` is a short slug for this
     work — e.g. `copy-trade-paper-engine`, `pipeline-fix`, `v1-audit`)
     with a prioritized list of feature-sized sections. Each section
     should be discrete work the loop can later pull as its next task.
     Sizing rules for sections:
     - **Must change code.** Verification, regression sweeps, "make sure
       X still works," and "run the test suite" are NOT sections — they
       belong inside step 7 of an actual code-change section.
     - **Feature-sized, not chore-sized.** Aim for a feature or sub-feature
       an engineer would describe as discrete work. A 3-line clamp tweak
       or a one-import deletion is too small — bundle small related
       changes into a larger section.
     - **Too big is fine.** Sub-tasks added in step 6 (audit findings)
       and mid-execute will break it down naturally. Don't shrink the
       scope artificially to make a section feel bite-sized.

     Then call the plan tool (`update_plan`) to repopulate with a fresh
     nine-step loop and re-enter at step 1 with the updated plan.

   **Update the plan: mark step 9 done. The repopulated list (loop,
   advance, or zoom out) is the next iteration's starting state.**

## Self-extension

The point of this methodology is that one user prompt drives hours of
autonomous work. The loop keeps going until the result is actually good, not
until the first pass compiles. Specifically:

- Don't hand back after one iteration if the audit wasn't clean.
- Don't ask the user "should I continue?" or "what's next?" — after a failed
  audit or a finished section, the standing instruction is to keep going
  (loop or advance) on your own.
- Don't lower the bar to exit faster ("good enough" is not clean).
- Don't batch-defer issues to a "round 2 later" — append the next iteration
  now and work it.
- If you can't make progress on the current section — missing input,
  blocker, stuck — advance to the next section. Don't wait, don't ask. The
  exit is always "go to the next task."

## Keeping the list honest

- Update the plan at the end of each step. Add any new sub-tasks
  surfaced during the step before moving on. Never work off-list.
- Each of the nine steps gets its own plan item — never combine steps.
  Step 3 (Execute) can split into sub-tasks if scope is big; steps 1, 2, 4,
  5, 6, 7, 8, 9 each stay separate so each gate is its own checkbox.
- Mark tasks completed the moment they're done — don't batch completions.
- When step 6 or step 9 adds tasks, add them as discrete items with specific
  scope, not vague umbrellas.
- If the plan changes mid-execute (new info, blocked approach), update the
  list. Stale lists produce stale work.
- The plan is the source of truth for remaining work. If it is empty after
  a clean audit, immediately use step 9 to loop, advance, or zoom out and
  repopulate the plan unless interrupted by the user or hit by a hard blocker.
