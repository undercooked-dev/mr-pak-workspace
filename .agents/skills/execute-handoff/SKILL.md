---
name: execute-handoff
description: Route the execution of an agreed plan to Claude Opus 5.5 - xhigh effort for ordinary stages, max for high-complexity ones. Use when a plan is ready to implement, when handing a stage to another agent, or when deciding which model and effort should do a piece of implementation work.
---

# Execute handoff

Plans are executed by the `executor` agent: Claude Opus 5.5 at medium effort, for every stage. The plan carries the decisions and the result is checked afterwards, so the executor follows the stage and runs its acceptance check once. Do not override the agent's effort per call.

From Codex or another CLI, run `claude -p --agent executor "<brief>"` from the repository root.

## The brief

One stage per handoff. The executor starts with nothing but the brief, so include:

- the stage's steps, its output and its acceptance check, copied from the plan;
- the files to change, the files it must not touch, and who owns any shared file;
- what is already implemented and what earlier stages changed;
- the constraints that apply: accepted assets, budgets, tools the repository requires or forbids;
- whether automated tests are wanted. They are not, unless the repository's instructions say it is a production app that requires them; say so, so the executor writes none;
- whether the owner has asked for a commit. Without that, the executor does not commit.

For a larger handoff, a continuation, or anything involving assets, follow `feature-handoff` for what a complete brief contains.

## Order

Run stages in the plan's order. Run two at once only when they change disjoint files and neither depends on the other; otherwise their edits collide.

## After each stage

Read the report against the acceptance check before moving on. "Not done" and failed checks are part of the result; carry them forward, do not smooth them over.

- If the executor stopped because the plan left a decision open, settle it with the planner or the owner and hand the stage back with the answer added to the brief.
- For a stage that changes persistence or save data, changes a contract other code relies on, crosses several subsystems or includes a hard-to-reverse step, have `reviewer` check the result before you report it. Give the reviewer the plan stage and the changed files, not your conclusion.
- If a stage fails twice, stop executing and go back to `plan-handoff` with what was learned.

When you report to the user, keep three things apart: what was implemented, what an agent verified, and what the owner still has to accept.
