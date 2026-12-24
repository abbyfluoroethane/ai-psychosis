---
name: "agent-brief"
description: "Turn a chat into a brief that a coding agent with no context can run. Use for \"write a prompt for Claude Code\", \"make a brief\", \"hand this off\", or a runbook for an unattended agent."
---

# Agent brief

The reader is an agent in a new session. It has tools and access that you may not have, and it knows nothing from this chat. It will also believe whatever you write. So the most useful thing in the brief is a clear line between what was checked and what was guessed.

## Before you write

1. **Write the brief. Do not start the job.** "Set up X with Claude Code" means a brief for X, not configs for X. Include a draft file only if this chat already made one or the user asks.
2. **Pick the form.** Use one code block to paste for a single task on one machine. Use a `BRIEF.md` file for a project, or when other files go with it.
3. **Sort the facts.** Go through the chat and put every fact in one of three groups: checked here, said by the user, or guessed. Look up cheap guesses now.
4. **Find the gaps.** List what only the user knows. Ask about a gap only if it changes the whole plan. Mark the others `FILL IN: what goes here`.

## Sections

Use these in this order. Drop any section that would be empty. A small task may need only the goal, steps, and checks.

- **Goal.** One or two sentences: what exists at the end, and for whom.
- **Access.** Host, user, repo, paths, branch. Say where a secret lives, never what it is.
- **Current state.** What already works and must be left alone. What was tried and failed, with the reason.
- **Decisions.** Choices the user made, one line of reason each. The agent must not reopen these. If you made the choice, say so, because the agent may change it.
- **Known.** Checked facts, each with its source: a link, a file, or command output. Put the ones that are easy to get wrong first.
- **Unverified: test these, do not assume.** Every guess, each with a way to test it. If there are none, look again.
- **Steps.** Numbered. The first step looks and reports, and changes nothing.
- **Stop and ask.** The exact conditions that end the run.
- **Acceptance checks.** Commands or observations that prove the goal, each with the expected result. "It works" is not a check.
- **Out of scope.** Nearby work that the agent will be tempted to do.

## Steps that change things

- Put a backup before the first change, and say how to restore it.
- Ask the user before anything that deletes data, wipes a device, force-pushes, spends money, or touches production. Show the diff first.
- Do not upgrade, change versions, or pull a floating tag as a side effect.
- Before recreating a container or VM, confirm that its data is on storage that survives.
- If a check fails, stop and report. Do not improvise a fix.

**If the agent runs unattended**, nobody will answer a prompt. Mark each command that can hang, such as `sudo`, an interactive installer, or a login. Give a non-interactive form or tell the agent to skip it and report. Leave out steps that need approval, and list them for the user to run.

## Check the brief

1. Read it as the agent. Replace "the server", "that file", and "as discussed" with the real thing.
2. Run what you can run here: parse the YAML, open the links, test the commands. Move whatever you could not test to **Unverified**.
3. Search it for passwords, tokens, and private details. Remove them.
4. Cut anything that the agent can learn from the repo in one command.

## Deliver

Give the brief first. After it, tell the user only:

- Which `FILL IN` markers to complete.
- Any decision they should make before they hand it off.
- The weakest part: the guess most likely to break the plan.