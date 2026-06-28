---
name: safe-folder-organizer
description: "Safely organize messy local project folders with Codex. Use when asked to inventory, classify, rename, move, document, or clean up local files while preserving safety: read-only first pass, user-confirmed plan, no deletion, logs, AGENTS.md rules, and a pending-confirmation list."
---

# Safe Folder Organizer

Use this workflow to turn a messy folder into a clean project package without losing context.

## Workflow
1. Confirm the working folder and boundary. Operate only inside that folder.
2. Create or update `AGENTS.md` with safety rules: Chinese responses when appropriate, read-only first pass, no deletion, risky actions require confirmation, unknown files go to a pending list, update logs after each run.
3. Run a read-only inventory before changing anything. Count file types, identify likely purpose, duplicates, old versions, unclear files, and missing materials.
4. Propose a folder structure, naming rules, pending-confirmation policy, and output files. Wait for user confirmation before moving or renaming.
5. Execute only the approved plan. Prefer moving over deleting; preserve originals when uncertainty is high.
6. Produce `README.md`, `待确认清单.md`, and `整理日志.md`.
7. For follow-up adjustments, restate the adjustment plan first, then execute after confirmation.
