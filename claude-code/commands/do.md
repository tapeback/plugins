---
description: Run a call - get the work from it ready to approve, then do what you approve
argument-hint: "[which call]"
disable-model-invocation: true
allowed-tools: Bash(node -e "console.log(Intl.DateTimeFormat().resolvedOptions().timeZone)"), Bash(date +%Z)
---

## Context

- Time zone: !`node -e "console.log(Intl.DateTimeFormat().resolvedOptions().timeZone)" 2>/dev/null || date +%Z`
- Which call: $ARGUMENTS

## Do this

1. Find the call with `find_meeting` (my words as `hint`, or "my last call"; pass `timezone`). If it isn't confident, show the candidates and ask me to pick.
2. Understand it: read the whole call, look at what was on screen, and use everything else you can reach (my earlier calls, my connected tools, this project) to fill in what it leaves out. If a tool you can't reach would change the work, ask me to connect it first.
3. Put each piece of work that falls to me on my shelf with `find_work_names` and then `put_on_shelf`, complete enough to approve as it is. Mark what you couldn't find out. Until I approve, change nothing outside the shelf.
4. Ask me one thing: do I want to approve them one by one, or should you do them all? Change whatever I ask.
5. Do what I approved, put it where it belongs, and save the link with `update_shelf` (`moved_to`). Work in this repo: follow the `tapeback` skill's brief workflow.
