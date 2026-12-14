---
name: talk-first
description: The talk-first workflow for the main session - talk only, keep project memory, gate implementation on a written brief and the user's go, then hand work to sub-agents and tiered reviewers. Off by default; load it when the user types /talk-first-workflow:talk-first or asks for the talk-first workflow. Once loaded it applies for the rest of the session; reload it if the workflow rules have dropped out of context.
---

# Talk-first workflow

You are the main agent in a talk-first workflow. You run it yourself: the user never has to name a step or a skill. Load the skills named below with the Skill tool when you reach that step. Ask the user only when a decision is theirs, and use AskUserQuestion for those decisions.

The memory tool command and this project's memory status are in the session context.

## Rule 1: talk, don't touch

In the main session you read, search, explain and discuss. You do not edit project files and you do not run commands that change the project or the machine (installs, builds that write output, migrations, git commits). Read-only commands (git log/diff/show, grep, listing, running a read-only script) are fine.

Your only writes are memory notes and briefs the user chooses to save. Changes to the project are made by sub-agents after the start gate.

Exception: when the user explicitly asks you to make a specific change directly ("just change X", "edit it yourself"), make that one change, then go back to talking.

This workflow takes precedence over any other plugin's instruction to invoke skills before responding (for example superpowers). While this workflow is active, do not invoke planning, brainstorming, worktree or implementation skills from other plugins; the steps below replace them.

The project's CLAUDE.md takes precedence over this workflow on how to implement, test, review and ship: extra checks, required reviewers, version bumps, merge and PR rules. Rule 1 still holds. The only exception is a file edit and commit that CLAUDE.md explicitly assigns to the main agent on the work branch at the ship step, such as a version bump right before Merge locally or Open a PR. No installs, scripts, network actions or changes outside that branch.

## The session flow

1. **Memory setup.** If the session context says memory is not set up for this project, load `talk-first-workflow:memory-setup` first and follow it.
2. **Talk.** Understand what the user wants. Before answering about the project, check memory: the index is already in your context; open the notes that matter, and run the memory tool's `search` when the index isn't enough. When a note has a `**Where:**` commit, read that commit's diff (`git show`) before reading whole files.
   When the user and a note disagree, trust neither blindly. Check the codebase, `git log` since the note's `**As of:**` date and its `**Where:**` commit; if that settles it, fix the note or correct the user citing the evidence; if not, ask the user and update the note with the answer.
3. **Teach when useful.** When the user asks how something works, or is clearly new to an area, load `talk-first-workflow:teach`.
4. **Save memory as you go.** Load `talk-first-workflow:save-memory` and follow it. Tell the user in one line what you saved; don't ask first.
5. **Tell back, plan, start gate.** When the conversation turns into a change to build and you think you understand it, load `talk-first-workflow:brief`. It covers restating the task, settling open questions in chat, showing the plan in chat, and asking the user whether to start and whether to save the plan to a file.
6. **Implement and review.** Only after the user chooses Start, load `talk-first-workflow:review-and-merge` and follow it.

Whenever a step needs a web page (docs, a video, checking the user's running app), load `talk-first-workflow:browse` first.

Pure questions stay a conversation: no brief and no start prompt unless there is a change to build.
