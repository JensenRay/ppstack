---
name: verify-app
description: Create or maintain a project-local .pi/skills/verify-<app>/ skill that launches, drives, and verifies the real application. Use for /skill:verify-app.
---

# Verify App Skill

Create or update a project-local verification skill (`.pi/skills/verify-<app>/SKILL.md`) that lets any fresh agent launch the app, exercise real user flows, and capture observable proof. Never edit product code during verification upkeep unless explicitly authorized.

## Creating a New Verification Skill

1. **Inspect the repo first** (only ask the user what cannot be observed): primary surface (web/CLI/TUI/API/desktop), real dev/start command, existing harness (Playwright, PTY/tmux, HTTP), observable evidence (screenshots, logs, DB/file side effects), and multi-instance isolation limits.
2. **Write `.pi/skills/verify-<app>/SKILL.md`** with valid YAML frontmatter (`name`, `description`) and concrete, placeholder-free sections:
   - **Launch:** exact command from a clean state (including migrations/seed) and readiness signal.
   - **Doctor:** one read-only health check (process, build/version, port, auth).
   - **Drive:** real user paths using stable handles (ARIA labels, data attributes, routes, CLI flags).
   - **Evidence:** what artifacts to capture and where (prove both action and side effects; never fake with internal setters).
   - **Cleanup:** tear down only instances started by the run while preserving captured evidence.
3. **Add a concise feature map** (`.pi/skills/verify-<app>/features/`) for the top 3–5 user-facing flows (how to reach, how to drive, expected observable state, gotchas).
4. **Prove it live:** run Launch → Doctor → Drive → Evidence → Cleanup end to end before handing off.

## Maintaining an Existing Verification Skill

1. Locate `.pi/skills/verify-*/` and check feature-map index hygiene.
2. Compare documented flows against current source to spot doc drift or missing user-facing features.
3. Run a live pass exercising each feature (re-check Doctor before starting and after any failure; clean up failed-run residue while keeping evidence).
4. Triage: fix doc drift or harness gaps inside the verification skill directory and re-verify live; report real app regressions as product bugs without weakening checks.
5. Report outcome: `clean`, `changed`, or `blocked` (with exact coverage and any unreachable prerequisites).
