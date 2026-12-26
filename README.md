# What to do when you've deleted the wrong AI agent

On 2 December 2026 I deleted the agent that looks after all my other AI agents. The app had no undo. That night everything it had saved was moved into one folder, the app was started again, and I had a message ready for the new agent: rebuild the old team from that folder.

This is the part of it you can use.

1. **Don't reset anything.** Quit the app, and copy the folder where it keeps its data. Mine was a hidden one in my home folder.
2. **Take out what the new agent needs:** the old instructions, the notes, and the work that goes with them. Put copies of those in a folder of their own, and check each one against the original. Leave out keys, passwords and everything else the app saved.
3. **Make a new agent for the same job.** Give it the message below, with that folder's address where it says PATH. If the app can't make one without a reset, stop there, and ask the people who make it.

## Paste this into the new agent

```text
The folder is: PATH

It holds what my old AI agents left:
their instructions, their notes and
their work.

1. Read it. Don't change, move or
   delete anything in it.
2. List every agent you can find in
   there: its name, its job, and the
   files that were its own.
3. Show me the list, and wait for my
   yes.
4. Set them up again one at a time,
   with their old instructions. If
   something's missing, tell me.
   Don't make it up.
```

## Before you need it

The day after, I gave every agent one more rule: back up your work, every day.

In Claude Code a project's agents are [files in `.claude/agents`](https://code.claude.com/docs/en/sub-agents). Commit them to Git, and a deleted one is still in there. Ask Claude Code to find that one file in the last commit that had it, and to show it to you before it puts anything back.
