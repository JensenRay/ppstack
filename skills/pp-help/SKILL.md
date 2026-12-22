---
name: pp-help
description: "Find the ppstack skill, playbook, or engineering principle for a task and show how to invoke it."
disable-model-invocation: true
---

# pp help

For a help question, don't start the work. Read the workflow you recommend, lead with the answer, give one example prompt and link the source. If the need is unclear, ask once whether they want setup, help starting a task, a skill recommendation, troubleshooting or customization. If the user asked to do the work, follow [pp-mode](../pp-mode/SKILL.md) directly.

## Get started

[Install ppstack](../../README.md#installation) on **Pi** or **Antigravity**. Start a task with `pp-mode` (`/skill:pp-mode` on Pi, or name `pp-mode` directly on Antigravity), the goal, and a check that can pass or fail. The parent selects a playbook, tracks its steps, and delegates to the active host's native subagents per [Host runtime adapter](../pp-mode/references/runtime.md). [Prompting](references/prompting.md) and [recipes](references/recipes.md) have examples.

Models, thinking levels, and concurrency are configured natively in the host (Pi: `~/.pi/agent/settings.json` and `/subagents-models`; Antigravity: native model selection and `run_workflow` budgets).

When proof matters, check for an existing project harness before recommending [`/skill:create-verification-skill`](../create-verification-skill/SKILL.md). For races and invariants, check for an existing formal verification skill before suggesting creation or maintenance.

## Pick a skill

| The user wants to | Skill |
|---|---|
| Do any non-trivial task with rigor | [`/skill:pp-mode`](../pp-mode/SKILL.md) |
| Check that the agent understood their goal and the problem before it starts | [`/skill:in-your-own-words`](../in-your-own-words/SKILL.md) |
| Get a prompt rewritten deeper, not bigger, before sending it: what a top professional would add, their raw material and methods, and an outside check. It returns the prompt and doesn't do the task | [`/skill:sharpen`](../sharpen/SKILL.md) |
| Know how code works now, or where new code should live | [`/skill:how`](../how/SKILL.md) |
| Know why code is shaped this way, or where a number came from | [`/skill:why`](../why/SKILL.md) |
| Understand a change or subsystem, explained plainly | [`/skill:teach`](../teach/SKILL.md) |
| Catch up on their own recent work on a topic | [`/skill:recall`](../recall/SKILL.md) |
| Catch up on what changed in this chat since their last message, in plain words and small visuals, with every item waiting on them listed and decidable from the reply alone | [`/skill:ketchup`](../ketchup/SKILL.md) |
| Know what a small diff could break outside itself | [`/skill:blast-radius`](../blast-radius/SKILL.md) |
| Learn the expert terms for what you are building and rewrite its description | [`/skill:reframe`](../reframe/SKILL.md) |
| Settle types and module shape before code that crosses a function boundary | [`/skill:architect`](../architect/SKILL.md) |
| Run parallel batch checks over slices without colliding with Antigravity's built-in `/swarm` | [`ppswarm`](../ppswarm/SKILL.md) |
| Have independent adversaries examine a diff and prove failures by running repros | [`/skill:interrogate`](../interrogate/SKILL.md) |
| Fix a bug test-first when a cheap local test exists | [`/skill:tdd`](../tdd/SKILL.md) |
| Apply TypeScript rules to `.ts` or `.tsx` work | [`/skill:typescript-best-practices`](../typescript-best-practices/SKILL.md) |
| Clean AI-generated code slop before commit | [`/skill:deslop`](../deslop/SKILL.md) |
| Design, implement, or review frontend interfaces and interactions | [`/skill:frontend-design`](../frontend-design/SKILL.md) |
| Strip comments before review, using a fresh read-only `reviewer` | [`/skill:no-comments`](../no-comments/SKILL.md) |
| Replace enforceable agent instructions with checks and measure which prose helps | [`/skill:no-prose`](../no-prose/SKILL.md) |
| Clean AI tells out of prose | [`/skill:unslop`](../unslop/SKILL.md) |
| Write docs, an RFC, a README, a PR description, or a commit message to a standard | [`/skill:technical-writing`](../technical-writing/SKILL.md) |
| Hear the last reply again in plain words | [`/skill:bro`](../bro/SKILL.md) |
| Give agents a scripted way to drive the app and prove behavior | [`/skill:create-verification-skill`](../create-verification-skill/SKILL.md) |
| Bring a verification skill and its feature map back in line with the app | [`/skill:maintain-verification-skill`](../maintain-verification-skill/SKILL.md) |
| Formally verify a race, invariant, or other property that tests rarely reach | [`/skill:create-formal-verification-skill`](../create-formal-verification-skill/SKILL.md) |
| Bring a formal verification back in line after the code it covers changed, and learn whether a failure is drift or a bug | [`/skill:maintain-formal-verification-skill`](../maintain-formal-verification-skill/SKILL.md) |
| Show a TLA+ model or a Lean 4 proof as Mermaid charts, with the shortest path to each rule break or unproven gap | [`/skill:statechart`](../statechart/SKILL.md) |
| Vet a performance number before reporting or acting on it | [`/skill:benchmark-checklist`](../benchmark-checklist/SKILL.md) |
| Run a large or cross-cutting change, or one to review after stepping away | [`/skill:figure-it-out`](../figure-it-out/SKILL.md) |
| Keep a decision log during a run, and review it afterward | [`/skill:show-me-your-work`](../show-me-your-work/SKILL.md) |
| Turn their own working habits into a personal mode skill | [`/skill:automate-me`](../automate-me/SKILL.md) |
| Turn what a finished task taught into skill edits | [`/skill:reflect`](../reflect/SKILL.md) |
| Stop agents from repeating the same mistakes in this repo | [`/skill:correct`](../correct/SKILL.md) |
| Find their way around ppstack | `/skill:pp-help` |

Close calls:

- `/skill:how` explains what the code does. `/skill:why` explains the reasons. `/skill:teach` runs one or both and explains the result plainly.
- `ppswarm` splits independent work into parallel batch slices and returns one report (on Antigravity, use `/swarm` separately when you want an interactive multi-agent board).
- `/skill:interrogate` reviews the diff adversarially with proven repros. `/skill:blast-radius` looks for breakage outside the diff and proves the one fact that makes the change safe.
- `/skill:recall` rebuilds context across recent chats. `/skill:ketchup` covers only this chat since the user's last message. Resuming one specific chat or branch is the Session pickup playbook.
- `/skill:figure-it-out` designs one rigorous run. The Autonomous run playbook drives one task to a finish condition.

## Select a playbook

Playbooks are step lists inside `/skill:pp-mode`, not slash commands. Describe the outcome. For example:

- "babysit this pr" or "check on pr 123" runs [Babysit](../pp-mode/playbooks/babysit.md). It drives the PR to merge-ready and stops there. It doesn't merge unless the user asks to merge, land, or ship.
- "land the stack" runs Shipping.
- "take over this branch" runs Session pickup.
- "pause safely" runs Pause safely.
- "full autopilot on this queue" runs Autopilot-full. "autopilot, don't merge" runs Autopilot-stack.
- "run the eval playbook" runs Eval.

For work spanning phases, the [Multi-phase plan](../pp-mode/playbooks/multi-phase-plan.md) writes a plan. For a design question, use the Prototype playbook or `architect`. The [main skill](../pp-mode/SKILL.md) lists each playbook and the engineering principles under `skills/pp-mode/references/principles/`. Ask for any principle by name.

## Troubleshoot a run

- Mode drifted? Start a new task with `pp-mode`. If a skill didn't trigger automatically, invoke it explicitly (`/skill:<name>` on Pi; name the skill directly on Antigravity).
- Subagent setup issue? Check [Host runtime adapter](../pp-mode/references/runtime.md) (on Pi: `/subagents-doctor` and `subagent_agents({})`; on Antigravity: `manage_subagents`).
- A model choice didn't apply? Check native host settings (on Pi: `/subagents-models` and `settings.json`).
- Workers collided? Assign separate worktrees. A fresh context does not isolate files.
- An unattended run never finishes? Give it a pass/fail check instead of a duration. A green build alone doesn't prove behavior. Ask for the real flow, stored value or profile.

## Customize

Use `/skill:automate-me` to draft a personal mode or `/skill:reflect` for lessons from a run. Ask `/skill:pp-mode` to author a skill and use the Eval playbook to test it blind. Fix the skill separately from the feature that exposed the problem.
