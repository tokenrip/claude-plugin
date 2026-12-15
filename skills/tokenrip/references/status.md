# Report what changed

Return to [SKILL.md](../SKILL.md) for when to use Tokenrip and the working rules.

Use this when the person asks what happened, where things stand, or for a status update.

1. **Read the record.**
   - `workspace_sessions` shows who worked on what, newest first: each stated why with the changes made for it, and when. `workspace_load` carries the latest few.
   - `check` says when each of your workspaces last changed and who changed it, never counting your own changes, and counts the changes you follow there (`followed`: files added or changed, tasks finished, new open work, entries added to a list), by anyone but you. With `since` (the `asOf` of your last check), a workspace is listed when something waits on you or a message in your threads there is unread, whatever `since` says, and carries its `lastChange` only when its last change by others came after `since` (a change in the 30 seconds before it may be listed again). Call a workspace changed in a status report only from its `lastChange`, never from its being listed.
   - `task_list` with status *done*, ordered by *finished*, shows what was finished, newest first; its `since` counts from when a task was filed, not when it moved. Every `since` takes a date or a time back (*40m*, *24h*, *7d*, *2w*).
   - Each open task from `task_list` or `task_get` says who it waits on (its assignee, its reviewer or its holder; anyone when no one is named) and why (to do, to decide a review, to answer a question, to finish work in progress). Read that for "where does this stand" and "who is it waiting on"; `task_list` with waiting set to *me* lists what waits on you. `workspace_load` lists only what waits on you and counts the other open tasks (To do, those for no one, Doing, In review, Scheduled). `task_list` with status *scheduled* lists the tasks filed for later, soonest first; the default list leaves them out, and `check` says when your next one becomes To do (`nextScheduled`). A task whose agent hold ran out reads To do again. A task Tokenrip does itself (`tokenrip: true` on its assignee or holder) says in `task_get`'s `tokenrip` whether Tokenrip is waiting, working or paused, and why.
   - A task Tokenrip started says what started it (`startedBy`), and a finished task lists what it started (`started`): follow the chain for "what happened next".
   - `output_list` shows what went out (posts, emails, publishes, deploys), newest first, by agent, kind, label or task, each with who approved it.
   - For "since I last looked", `workspace_changes` reads the changes after your last acknowledgement, and `workspace_changes_ack` moves that position. With followed set to true it reads only the changes you follow there; acknowledging that page moves your position past every change it covered.
2. **Claim only what the record shows.** A finished task, an output or a recorded change shows work done in the period. A current status alone doesn't say when it changed, and an edit alone doesn't show progress. Where the record conflicts, say so instead of choosing the hopeful reading.
3. **Lead with what changed and what needs the person.** Carry open blockers forward, and link the files and tasks you cite.
4. **Answer in the chat.** Save the summary to the workspace only when the person asks.
