---
name: finish-step
description: End of a build step or session in this project. Use when the user says the step is tested, the test passed, it works, or similar, or says "commit". Updates the docs, gives the commit message, and commits only this session's files when the user says "commit" (in a worktree: when it is tested). Not when only part of a test checklist passed.
---

# Finish a step

Phase 1 runs when the user says the whole step is tested. Phase 2 runs when the user says "commit" (for a check-in commit in the middle of a step, skip phase 1, but still follow "Commit message"). In a worktree (the branch isn't main), "tested" is also the "commit": run both phases without waiting.

The to-dos are GitHub issues: read ~/.agents/skills/build-issue/github-tracker.md (statuses, comments, closing lines) and docs/tracker.md if this chat hasn't yet. `tracker.py` below is the script it describes.

## Commit message (every commit)
Give only the message, as plain text in a code block (no git or PowerShell commands):
- A subject line under ~60 characters, then a blank line and at most 5 short "- " lines saying what changed.
- The last line, after a blank one, names the issue. Before the user has tested it: `Refs #N`. The commit after "tested": `Fixes #N`, for a step `Fixes #<the step's sub-issue>`; the last step's commit also has `Fixes #N` for the whole issue. Never "Fixes" for something not tested: GitHub closes the issue at the push.
- No measurements, user choices, review findings, test lists or doc lists: they already live in the issue's comments or the docs.

## Phase 1: docs and commit message
Only when the user has tested the whole step; if part of the test failed, fix that first.
- Run the checks in CLAUDE.md "Build specifics"; all must pass. Right now: `ruff check .`, `ruff format --check .`, `pyright`, `pytest` and the GUI test `pytest tests/gui/window_gui.py` (from the project folder, `.venv` active). If CLAUDE.md lists different commands, CLAUDE.md wins.
- Check the changed files for anything on the "Never in tracked files" list in CLAUDE.md: personal paths, the GitHub login, downloaded videos or audio.
- A Progress comment on the issue, or on the step's sub-issue (`tracker.py comment`), ~10 lines at most, starting "Progress (YYYY-MM-DD): " or "Progress, step X (YYYY-MM-DD): ": what was built, the user's choices, what the next step must know and does; a measurement only if it decided something. If this changes the plan of a later step, edit that step's sub-issue.
- Update the docs the change affects (CLAUDE.md "Build specifics": Docs to update): README.md (headline features, install and run steps, Credits), help text in the app, and docs/local.md when commands or tool paths changed.
- If CHANGELOG.md exists and users can see the change, add one plain-language line under Unreleased (not for refactors or tests).
- Check that this step's findings, dead ends and decisions are written down: docs/research/ and docs/decisions.md.
- If the step added anything made by someone else (a library, tool, asset, or copied or adapted code), add it to README.md "Credits" with its author, license and link.
- The commit message, as in "Commit message" above.
- Say what comes next: the next step, or the first Todo card (`tracker.py list --status Todo`; empty: say so and name the Backlog cards that aren't `someday` or `on-hold`, if any), with one plain sentence on what it does, and the command to start it in a new chat, in its own code block: `/build-issue N`, or `/build-issue N, step B` for the next step of a bigger issue. On the line before it, the model to pick (the build-issue skill's model check: Opus for open design, format research or a bug with an unknown cause; Sonnet when the design is written down; Haiku for docs only), e.g. "Sonnet: the design is in the issue's comments".

## Phase 2: commit (when the user says "commit", or "tested" in a worktree)
Other Claude sessions may be editing this folder at the same time.
1. Run git status. Show the files this session changed; list any other changed files as "left untouched (another session)".
2. Stage only this session's files, by explicit path. Never git add -A, git add . or git stash. Check `git diff --cached --stat` before committing.
3. Commit with the message given earlier in this session. No Co-Authored-By or other attribution lines.
4. Never push; the user pushes.
5. After the commit that follows "tested": move the card, or the step's sub-issue, to Tested (`tracker.py move`). With the last step, the parent issue too. A step with another one after it: the next step's sub-issue goes from Backlog to In progress on the same branch. Never close an issue: the user's push does that.
