# Dispatch with `pi-subagents`

Thin Pi adapter for `ppstack`, targeting `pi-subagents` v0.91+. Use only when delegation is authorized by the request or applicable instructions.

## Native tools (`pi-subagents` v0.91+)

Use the nine standard tools directly (do not call legacy `subagents_enable`, `subagent({ action })`, `subagent({ workflow, args })`, or `subagent_supervisor`):

- `subagent` — start one child (`{ agent, task, cwd?, worktree?, context?, model?, label?, async?, options? }`) or parallel children (`{ tasks: [{ agent, task, cwd?, model?, label? }] }`). Omit `async` to run in the background (completion wakes the session); pass `async: false` only when this turn must block.
- `subagent_workflow` — run multi-step or rolling JS workflows (`runs.run`, `runs.all`, `runs.lanes`, `runs.steer`) via a ```` ```js workflow ```` block or `script` / `file` / `name`.
- `subagent_agents` — list available agents or describe one (`subagent_agents({})`, `subagent_agents({ agent: "reviewer" })`).
- `subagent_status` — inspect runs, child questions, transcripts (`view: "transcript"`), or fleet (`view: "fleet"`).
- `subagent_steer` — redirect a live run (`steer` or `follow_up`).
- `subagent_resume` — continue a paused or finished run (`subagent_resume({ id, message })`), or relaunch an interrupted workflow without `message`.
- `subagent_stop` — end runs (`ids: [...]`), or pause for later resume with `interrupt: true`.
- `subagent_wait` — block until runs finish when the current turn needs the result.
- `subagent_reply` — answer a child's `contact_supervisor` question (`replyTo`, `message`).

Rarely used tools (`subagent_worktree`, `subagent_mission`, `subagent_schedule`, `subagent_watchdog`, etc.) are loaded via Pi's `tool_search` when needed.

## Native agent mapping

`ppstack` defines no custom agents. Map upstream `pstack` roles to `pi-subagents` built-in agents:

| Upstream role / task | Native agent | Notes |
| --- | --- | --- |
| Implementation, bug fixes, refactors, perf fixes, PR owners | `worker` | Single writer (`read, grep, find, ls, bash, edit, write, contact_supervisor`), defaults to `fresh` context. Pass `worktree: true` when isolating writers. |
| General-purpose tasks, `swarm` slices, `interrogate` probes, `why` history queries, independent verification runs | `delegate` | Lightweight child (`systemPromptMode: append`, full core tools, no default reads). Pass `worktree: true` or a disposable `cwd` whenever it writes or runs probes. |
| Strict read-only review, `no-comments` audit, `how` explanations, transcript/decision audits, blind grading | `reviewer` | Strict read-only allowlist (`read, grep, find, ls, watchdog_diff, contact_supervisor`). Always use `context: "fresh"` for independent reviews. |
| Fast codebase recon and file/entry-point mapping | `scout` | Low thinking, outputs compressed context. Has `bash` and `write` for `context.md`, so do not use it when strict read-only isolation is required. |
| Plan/design second opinion, assumption challenge, drift check | `oracle` | Read-only advisor (`read, grep, find, ls, bash`), defaults to `fork` context. Replaces cross-vendor second opinions with a fresh/focused advisory critique. |
| External docs/web research and source verification | `researcher` / `evidence-auditor` | Uses `pi-web-access` when installed. |

Check `subagent_agents({})` if you need to confirm available agents or user/project overrides.

## Brief the child

Resolve `<mode>` to the absolute directory of [pp-mode](../SKILL.md) in this installation.

- Start every delegated task with:
  `Read <mode>/worker.md before anything else.`
- Follow with the goal, scope (paths or worktree), acceptance/proof criteria, and any skill files the child must follow as **absolute paths** (`<mode>/SKILL.md` for playbook workers, `<skills-dir>/<skill>/SKILL.md` for routed skills). Pi expands `/skill:name` only in user input, and hidden skills (`disable-model-invocation: true`) are not auto-injected into children.
- For `/skill:no-comments`, launch `reviewer` with `context: "fresh"` and instruct it to read `<skills-dir>/no-comments/references/comment-sicko.md` after `worker.md`.

Example single worker launch:

```js
subagent({
  agent: "worker",
  worktree: true,
  context: "fresh",
  label: "Fix empty CSV export",
  task: `Read ${mode}/worker.md before anything else.\nRead ${mode}/SKILL.md in full.\nGoal: ...\nScope: ...\nProof: ...`
})
```

Example parallel batch:

```js
subagent({
  tasks: [
    { agent: "reviewer", label: "Check edge cases", task: `Read ${mode}/worker.md before anything else.\n...` },
    { agent: "reviewer", label: "Check callers", task: `Read ${mode}/worker.md before anything else.\n...` }
  ]
})
```

## Prepare a diff review

`reviewer` cannot run git commands, and `watchdog_diff` only inspects uncommitted working-tree changes (it misses committed branch diffs). For a branch review, resolve `merge_base` with `git merge-base "$base_ref" HEAD` and capture review inputs in a temporary directory outside the reviewed repo:

| Input | Parent command |
| --- | --- |
| Committed patch | `git diff --no-color --no-ext-diff --no-textconv --binary --full-index "$merge_base" HEAD --` |
| Staged patch | `git diff --no-color --no-ext-diff --no-textconv --binary --full-index --cached HEAD --` |
| Unstaged patch | `git diff --no-color --no-ext-diff --no-textconv --binary --full-index --` |
| Untracked files | `git -c core.quotePath=false ls-files --others --exclude-standard --` |

Pass each reviewer absolute paths to the generated patch files, untracked manifest, and target files/worktree. When an adversary needs to execute probes against uncommitted changes (as in `interrogate`), reproduce staged/unstaged patches and untracked files in a disposable worktree at `HEAD` and pass that worktree as `cwd`. Report any input that could not be reproduced as a coverage gap.

## Models, thinking, and concurrency

Use native Pi / `pi-subagents` configuration in `~/.pi/agent/settings.json` or `.pi/settings.json` (`subagents.defaultModel`, `subagents.defaultThinking`, `subagents.maxThinking`, `subagents.agentOverrides.<role>`). Inspect live mappings with `/subagents-models`.

- Leave `model` unset unless the user explicitly requested a model or thinking override (e.g., `provider/model:high` or `:high`).
- Single-provider independence comes from `context: "fresh"` (no inherited reasoning bias) and explicit role/angle separation, not cross-vendor model panels.
- If delegation is unavailable or fails, report the failure cleanly; run permissible local checks only when appropriate and label them as single-agent evidence.
