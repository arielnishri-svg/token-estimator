# Token estimator

A chat client that counts tokens and estimates cost before every Claude API call, with a side-by-side model comparison.

## Your role here
Work only on this project. Leave other projects and vault-wide strategy to sessions opened in the vault.

## Context
- Vault note: ~/Documents/Second Brain/Projects/Token estimator.md. Read its Status, Notes and Claude next before working. Ariel's to-dos for it are in Tasks.md tagged [[Token estimator]] (in "## New" or under "### Token estimator"). The current next step lives there, not here.
- Notebook: NOTEBOOK.md in this folder. Read it if it exists. Never undo its "Decisions made" without asking.

## Skills
Central skills in ~/.claude/skills and plugins load everywhere, so nothing is copied here. Most useful for this project: Ask which project skills fit; add them here as you use them.
A new skill only this project needs goes in .claude/skills/ inside this folder.

## Write back
After any change to the project, add a dated line under "## Log" in the vault note (newest first), update "Next step" if it changed, add the same line to log.md, then run `python3 ~/.claude/hooks/hot-build.py`.
Tasks.md is Ariel's one list. When a to-do there is finished, tick it as "- [x]" (the hourly run moves it to ## Done and logs it here). New actions for Ariel go in Tasks.md at the top of "## New" (newest first) as "- [ ] text [[Token estimator]]". Your own next steps: do them now, or list them under "## Claude next" in the vault note as plain bullets. Never add checkboxes to the vault note.
When something went better or worse than expected, add one line under "## Lessons" in the vault note (create the heading if missing): "- YYYY-MM-DD: what happened. Next time: what to do differently." Read Lessons before starting similar work.
