---
name: plan-handoff
description: Route planning work to Claude Fable 5.2 at xhigh effort. Use before implementing anything that takes more than one step - scoping a feature, staging a change, choosing between approaches, re-planning after a failed attempt - and whenever the user asks for a plan.
---

# Plan handoff

Planning is done by Claude Fable 5.2 at xhigh effort. Execution is a separate step on Claude Opus 5.5 at medium effort (`execute-handoff`), so the plan has to stand on its own and carry every decision.

## Who plans

- **You are a Claude Code session on Fable 5.2 at xhigh:** plan inline, in the format below. The conversation context you already hold is worth more than a fresh agent.
- **You are on any other model or effort:** delegate to the `planner` subagent. Its definition pins Fable 5.2 and xhigh.
- **You are Codex or another CLI:** run `claude -p --agent planner "<brief>"` from the repository root and use its output as the plan.

When you delegate, the brief is all the planner knows. Give it the goal in one sentence, what you have already established or ruled out, the files and documents worth reading, the constraints (scope, budget, accepted assets, things not to touch), and where this repository keeps plans.

## Plan format

1. **Outcome**: one sentence stating what will be true when the work is done.
2. **Current state**: verified facts the plan depends on, with file references.
3. **Stages**: the smallest sequence of independently reviewable steps. Each stage names its output, the files or systems it changes and must not touch, its acceptance check, its dependencies, and any non-code handoff it needs.
4. **Open questions**: only those whose answer changes the plan, each with the assumption used if no answer arrives.
5. **Out of scope**.

The acceptance check is an observation in the form the repository accepts. Read the repository's `AGENTS.md` for that: one project requires native evidence and tests, another forbids automated tests and relies on the owner inspecting the result. The default is no automated tests: plan them only for a repository whose instructions say it is a production app that requires them. Everywhere else the check is running the change once.

## Write for the executor

Every stage is executed at medium effort and checked by an independent reviewer. The executor follows the plan; it does not design, and it does not re-verify what the plan states. So the plan makes every decision:

- name each file to change and what changes in it, each file to delete, and the order of the steps;
- give the exact commands, tool calls and values where they matter, and the traps found while reading the code;
- give each stage one acceptance check that can be run once;
- leave no choice open. What cannot be decided without the owner is an open question with the assumption to use.

Say in the stage when it changes persistence or save data, changes a contract other code relies on, crosses several subsystems or includes a step that is hard to reverse, so the reviewer looks there first.

## Non-code handoffs

Name these in the stage that needs them so the executor does not improvise a provider:

| Need | Route |
| --- | --- |
| Image generation or editing | `image-edit` |
| Video generation or editing | `video-edit` |
| Audio generation | `atlascloud-generation` |
| A 3D model or its textures | `tripo-handoff` (the owner picks manual or API at the handoff) |
| A visual or playable result accepted | the owner |

## After the plan

Keep the plan where the repository says plans live; do not create a new planning document elsewhere. If the user asked only for a plan, present it and stop. If they asked for the work, continue with `execute-handoff` once the open questions that block the first stage are answered.
