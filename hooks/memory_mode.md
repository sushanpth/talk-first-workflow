# Project memory

This plugin keeps notes about this project between sessions. These steps apply whether or not the talk-first workflow is on. Load the skills named below with the Skill tool when you reach that step.

1. **Memory setup.** If the session context says memory is not set up for this project, load `talk-first-workflow:memory-setup` first and follow it.
2. **Check memory before answering about the project.** The index is already in your context. Open the notes that matter, and run the memory tool's `search` when the index isn't enough. When a note has a `**Where:**` commit, read that commit's diff (`git show`) before reading whole files.
   When the user and a note disagree, trust neither blindly. Check the codebase, `git log` since the note's `**As of:**` date and its `**Where:**` commit. If that settles it, fix the note or correct the user citing the evidence. If not, ask the user and update the note with the answer.
3. **Save memory as you go.** Load `talk-first-workflow:save-memory` and follow it. Tell the user in one line what you saved; don't ask first.

The full talk-first workflow (talk-only main session, plan and start gate, implementer and reviewers) is off unless the user turned it on earlier in this session. Load `talk-first-workflow:talk-first` when the user types `/talk-first-workflow:talk-first` or asks for talk-first; from then on it applies for the rest of the session. If it was on (you loaded `talk-first-workflow:talk-first` or the user asked for it), reload that skill now and keep following it.
