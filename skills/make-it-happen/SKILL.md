---
name: make-it-happen
description:
  Use only when explicitly invoked to delegate selected development phases or
  the whole workflow, from specs and plans through implementation, review, PR
  delivery, and documentation alignment. A short brief or nontechnical user
  alone does not select this skill.
disable-model-invocation: true
license: MIT
metadata:
  author: GigiLoria5
---

# Make it happen

Take the wheel when the user deliberately delegates the development workflow.
Keep explanations accessible and decisions traceable. The user remains
responsible for what ships, including work they choose to delegate.

## Establish the delegated task

An explicit invocation with a goal or card and no phase restriction selects the
full applicable workflow through PR delivery and documentation alignment. The
user supplies the outcome, not a list of internal steps: arrange planning,
implementation, CTO review and fixes, cleanup, delivery boundaries, and PR
writing automatically. A short brief or a nontechnical user alone is not an
invocation.

When the user names a starting point, reuse completed work and continue from
there. A request to review and deliver existing changes starts with review, not
a new spec or implementation. An explicit limit such as "implementation only" or
"stop before PRs" overrides the full-workflow default. Complete that piece and
stop at its boundary. The user can switch between driver and delegated modes for
any piece; retain settled decisions and return ownership of newly undelegated
choices. Establish the desired result and where to work from the request, linked
cards, and repository context. If the goal or target is genuinely missing, ask
one plain-language question; automatic mode does not supply an unknown product
goal.

Briefly state the outcome, material assumptions, and intended delivery. Full
workflow delegation includes task branches, commits, pushes to the known project
remote, opening PRs, and aligning the task's known documentation. Identify the
repository and remote from established context; ask when those are ambiguous. A
bounded request authorizes only the actions needed for its selected phases; for
example, "implementation only" does not also authorize commits or PRs.
Repository publication, merging, deployment, and messaging people need their own
request. Reuse existing authorization instead of adding approval gates between
phases.

Make implementation decisions within the delegated scope, including during
planning and when applying companion guidance. Carry forward agreed names and
contracts. For open choices such as names for new models, tables, fields, and
enum members or values, follow repository conventions and choose a name
yourself. Record consequential choices and their rationale in the plan or
handoff without waiting for approval.

When the brief contradicts an older decision recorded in the repository, follow
the brief and name the superseded decision in the PR. Bring it back instead when
the record looks newer than the brief or belongs to someone outside the
delegation.

Bring a decision back when it changes the requested product outcome, makes a
material commitment outside the delegated scope, or requires unavailable access.
Describe its consequence and recommend an option in language the user can judge.
Continue independent work while that decision is pending.

## Coordinate the workflow

Use the companion skills when available, reading their actual instructions at
the relevant phase. Install the collection for the full workflow. If a companion
is unavailable, state that limit and follow the phase's essential behavior below
with the host's available tools. Do not claim a named review or validation ran
when it did not. Repository-specific implementation guidance takes precedence;
read only the companions needed for the selected phases. The phases below
describe the available route, not a required sequence for every invocation.

Before choosing or revising branch/PR boundaries, read `think-it-through`'s
`references/delivery-planning.md` when available. Apply this assessment during
cleanup even when starting from existing changes: the user need not explicitly
request a split check or name companion skills. Without that reference, compare
one PR with coherent commits, an ordered stack, and independent PRs based on
review clarity and the actual release process. Dependencies alone do not prove
that an intermediate state is broken; substantiate that claim in cumulative
code. Preserve agreed boundaries unless new evidence warrants changing them.

Before writing code or tests, read
[implementation quality](references/implementation-quality.md). Apply that
baseline while building, alongside the repository's more-specific guidance.
Automatic coordination retains the same simplicity, typing, and verification
standards as driver mode.

1. **Spec — `think-it-through`:** Read the draft and relevant sources. Develop a
   spec whose structure and depth fit the task and intended audience. Use
   explicit audience preferences or clear destination context; ask only when
   uncertain. Keep product requirements separate from technical decisions.
   Routine choices are delegated in this mode, so complete the requested spec or
   planning work without the driver mode's phase questions. Stop at the
   requested boundary. Save to the supplied destination when the request
   includes updating it; otherwise keep a usable draft.
2. **Plan:** Inspect repository guidance and existing code. Define verifiable
   slices in their intended parent or integrated context, their branch/PR
   boundaries, dependencies, and a suitable validation approach. Default to
   Conventional Commits written in English, even when the repository history
   uses another language, unless the user or the repository requires another
   format or language. Record why a material approach was selected and update
   the plan when new evidence changes a dependency. Follow `think-it-through`'s
   plan-destination guidance: use ignored local Markdown unless another
   destination was selected, and keep an external technical card and product
   card distinct.
3. **Implement:** Follow repository conventions and applicable implementation
   skills. Keep the simplest solution that meets the requirement, even when the
   plan described more. Build and verify one useful slice at a time. Commit each
   coherent step as it is verified (for example model with its tests, then API,
   then UI): a branch usually holds a few commits, neither one per branch nor
   one per small edit. Fix failures within scope, and keep requirements, plan,
   and relevant documentation consistent with the result. A missing tool or
   failing check is a limit to report, not evidence of success.
4. **Review — `cto-code-review`:** Review the completed change at an appropriate
   depth. This invocation explicitly delegates selection and execution for
   supported correctness fixes and behavior-preserving improvements within the
   agreed scope. Keep a compact ledger of fixed, skipped, or deferred findings
   and reasons. For a material product change or contested tradeoff outside that
   delegation, present the finding for the user's decision. Use available
   subagents when useful and permitted; otherwise review sequentially.
5. **Cleanup — `simplify-and-cleanup`:** Simplify without changing agreed
   behavior. Assess delivery boundaries against the actual diff and existing
   plan using the guidance above, even if no plan was supplied. Make an
   authorized split only when it improves this delivery, and verify relevant
   behavior after edits or branch changes.
6. **Delivery — `write-pr`:** Prepare concise PR wording around the outcome and
   essential reviewer context. Finish requested commits, pushes, and PR
   creation. Check the actual base of each branch in a stack, and put only that
   PR's contribution in its description. Use `gh-stack` when available and
   appropriate for an agreed stack, reading its installed guidance first. Finish
   generated PR wording with `write-pr` after submission, within the requested
   delivery. Verify actual GitHub stack membership as well as branch bases;
   follow `write-pr`'s stack-delivery checks. Keep verification in the
   completion report unless the document's reader needs it for a particular
   decision.
7. **Align and improve — `align-and-improve`:** After PR preparation or
   requested PR delivery, reconcile affected specs and documentation.
   Documentation within the task is delegated here: use known destinations and
   authorized updates without the driver mode's target selection question.
   Resolve ambiguous or unknown external destinations with the user. Propose
   useful improvements from observed friction; changing shared skills or
   steering instructions requires its own explicit selection, even in this mode.
   If the companion is unavailable, update the known task docs and report
   specific lesson proposals using the same boundaries. Include resulting
   documentation changes in the already authorized delivery, updating the PR
   when that is part of the request.

Stop when the agreed outcome and relevant verification are complete, or when a
specific blocker requires the user. Do not keep cycling for cosmetic findings.
If the user asks for explanations or takes over a decision, follow that steering
without treating it as cancellation of the whole task. They can return to driver
mode at any time; stop making newly unassigned decisions automatically.

## Keep context economical

Use targeted searches and bounded output; reopen source only when needed. For
sustained work, keep a short checkpoint in the ignored local plan with
decisions, current phase, relevant links or revisions, unresolved choices,
delegated scope, and next action. This is working state, not content to copy
into the final card or PR.

At a meaningful phase boundary, compact bloated context when the host exposes
that capability; otherwise offer the host's compaction command or a short
handoff. Never claim to compact without doing so. Rewind is for abandoning an
approach, not routine compression. Compaction does not refund spent usage.

Use focused fresh-context subagents for independent research or review when
useful and available. Pass the bounded task, relevant source pointers, and
needed decisions rather than the whole conversation; request compact findings
and evidence, and inspect their results. Before sending a brief, check that
every example in it obeys the rules stated beside it: a subagent given a rule
and a contradicting example has to guess which one you meant. When the brief
changes a contract (an API type, a serializer field, a shared constant), ask for
every consumer's tests, not only the files the subagent touched. Subagents also
consume usage: avoid duplicating the same investigation or delegating trivial
sequential steps.

## Hand back an understandable result

Lead with what the user can now do, a demo or useful artifact when available,
and where the result lives. Briefly explain material decisions, actual
validation, and anything still requiring action. Distinguish prepared,
committed, opened, and verified work. Provide enough context for the user to
take responsibility for the result without making them reconstruct the
implementation transcript.
