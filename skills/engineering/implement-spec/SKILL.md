---
name: implement-spec
description: "Implement the result of /to-spec and /to-tickets in code."
disable-model-invocation: true
---

You have been provided a spec. This spec should have tickets associated with it, describing how to implement the spec.

If `workflow-authorization` is available, call the Skill tool with "workflow-authorization". Always follow the workflow authorization rules in the active instructions. Apply them before starting implementation, opening or editing a PR, posting comments, marking a PR ready, resolving tickets or cleaning up worktrees. Pass the relevant instructions to each subagent.

The issue tracker should have been provided to you. If not, tell the user to run `/setup-matt-pocock-skills`.

The goal is the entire spec implemented on a single **integration branch**, with every ticket resolved the way the issue tracker closes work.

The tickets are not a list of steps. They are a **task graph** with blocking relationships between them. This means there is always a **frontier** of tickets which are ready to be grabbed.

Choose the execution mode before starting the steps below.

- **Parallel mode** applies when delegation is available and permitted. Start every subagent with a fresh context window. Delegate ticket work, including debugging, to implementers. Keep small integration fixes local when delegation adds no value.
- **Serial mode** applies when delegation is unavailable or disallowed. Launch no subagents, including in skills you call. Perform exploration, implementation, merges, review and fixes yourself in sequence, using isolated worktrees. Follow the same task graph and authorization rules.

Communication to and from subagents should be sparse. Communicate primarily through **context pointers**: to the spec, tickets, research notes, and previous commits. Don't duplicate information already available via pointers.

**Implementer subagents** should be run in the background where possible for maximum concurrency.

## Steps

1. Read the spec and tickets to understand the task graph.

2. (optional) Explore the code or external documentation needed for the tickets. In parallel mode, use an **exploration subagent** that can save Markdown notes outside the repo where all implementers can read them.

3. Create the integration branch. If the issue tracker closes work through PRs, or the user asks for one, open a draft PR after the first merge in step 5 (a branch with no commits ahead of main can't open one), marked as closing the spec and tickets.

4. In serial mode, take one ready ticket yourself. In parallel mode, assign each ready ticket to a fresh **implementer subagent**. For each ticket, the implementer must:
   - Create a new branch and worktree from the integration branch, leaving existing worktrees untouched.
   - Call the Skill tool with `tdd` to build the ticket.
   - Merge the integration branch tip into the ticket branch before reporting done.

5. Merge each completed ticket into the integration branch. In parallel mode, use a **merger subagent** for this step.

6. After each merge, recompute the **frontier**. Repeat steps 4 and 5 for remaining ready tickets until all tickets are complete. In parallel mode, leave active implementers running and dispatch only unassigned tickets.

7. Once all tickets are complete, call the Skill tool with `code-review` on the integration branch. Pass along the execution mode. In parallel mode, assign the fixes to one fresh **implementer subagent**. In serial mode, make the fixes yourself.

8. If a draft PR exists, update its body, preserving closing references. Post the review reports as comments only when authorized. Otherwise, return the reports to the user. Mark the PR ready when permitted. If there is no PR, resolve tickets according to the tracker and report the integration branch. Follow the discovered rules for further delivery actions.

9. Clean up only the worktrees covered by the applicable cleanup authorization. Report any retained worktrees.
