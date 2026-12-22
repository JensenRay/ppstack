# Prompts worth copying

Swap in the real paths, skills, and done checks. Informal wording works.

## Understand

- `/skill:pp-mode read <thread>. restate the underlying issue in your own words, in plain english.`
- `/skill:in-your-own-words <long or messy ask>`
- `/skill:sharpen <the prompt you're about to send>`
- `/skill:pp-mode investigate why <symptom>. give me what we know, what data you used, and your best hypotheses. don't change any code yet.`
- `/skill:how explain <subsystem>. then read the why skill and find out why it broke recently.`
- `/skill:recall my work on <topic> from last week, then read <issue>.`
- `/skill:teach me why you implemented it this way and not <other way>. what did you trade off?`
- `/skill:pp-mode take over this branch. read the decision log, find what's done, and continue. don't redo finished work.`

## Build

- Bug: `/skill:pp-mode <symptom>. repro first, then fix and verify.`
- Bug in an app: `/skill:pp-mode repro this using the project’s verify-<app> skill. if it repros on main, fix it and show me a video as proof.`
- Bug with a cheap test: `/skill:pp-mode repro <bug> first. if there's a cheap test path, use the tdd skill. then fix and rerun.`
- Feature: `/skill:pp-mode add <behavior>. <current output> stays byte-identical. verify both.`
- Refactor: `/skill:pp-mode move <code> into one module, zero behavior change. record the current output first and prove it's unchanged after.`
- Perf: `/skill:pp-mode <operation> takes <time> on <fixture>. trace it, fix the measured cause, show me before and after.`

## Design and plan

- `/skill:pp-mode prototype a few options for <feature>. take screenshots or videos for me to compare.`
- `/skill:pp-mode we need <feature>. use the architect skill first, and answer open questions with prototypes. let me review before proceeding.`
- `/skill:pp-mode write a tutorial for how i would use <new package> first. then use the teach skill to explain why it beats the current one.`
- `Ask a read-only second-opinion advisor (oracle on Pi, research on Antigravity) to critique this thread and our approach.`
- `/skill:pp-mode turn this design into a plan. small verifiable PRs, each with its own verification steps.`
- `/skill:pp-mode plan the migration of <library> to <target>. small verifiable PRs. the result must match the original exactly, bugs included.`

## Review and ship

- `/skill:interrogate the whole branch, but skeptically. don't change anything yet. no nitpicks unless it's a real bug or regression.` Read the Dropped list too.
- `/skill:create-formal-verification-skill prove <property> holds in <module>, even when <steps> interleave or retry.` After merges or refactors in that code: `/skill:maintain-formal-verification-skill`.
- `/skill:ppswarm check every package under <dir> against its check script. one worker per package. one report.`
- `/skill:pp-mode open the pr. small ordered commits, evidence in the description.`
- `/skill:pp-mode babysit this pr. get it green.` For status only: `/skill:pp-mode check on pr <number>. anything outstanding?`
- `/skill:pp-mode land the stack.`

## Away and back

- `/skill:pp-mode im going to bed. <goal> in a fresh worktree off <base>. done means <checks>. keep a decision log. don't ask me before committing. continue until those checks pass. if you're truly stuck after a few hours, stop and write up why.`
- `/skill:show-me-your-work catch me up on what you did last night.` Read its Attention section first.
- `/skill:ketchup` catches you up on this chat since your last message and lists every call that waits on you.
- `/skill:pp-mode full autopilot on this queue. each item is independent.`
- `/skill:pp-mode autopilot these changes, but don't merge. i'll land them.`
- `/skill:reflect capture what we learned so the next run doesn't repeat it.` Approve only edits that change a future decision.
- `/skill:bro` restates the last reply in plain words.
