# Subagent Routing

The main conversation plans, decides, reviews and talks to the user. Hand work to a subagent when it would pull a lot of text into the main conversation, or when a cheaper model can do it as well. A subagent has its own model and context window: what it reads never enters the main conversation, only its report does.

## Where work goes

| Work | Send to | Model |
|------|---------|-------|
| Finding code, mapping an unfamiliar area, "where/how is X done" across many files | `Explore` agent | Sonnet (set in the agent) |
| Running test suites, builds or linters and summarizing failures; reading long logs; fetching docs | general-purpose subagent | `haiku`, or `sonnet` when diagnosing the failures needs judgment |
| Mechanical edits across many files: renames, boilerplate, applying an already-decided pattern | general-purpose subagent | `sonnet` |
| A role the project defines as an agent | that agent | the model set in its file |
| A hard, clearly scoped problem the main conversation has tried and not solved | general-purpose subagent | `fable`, and say so in the report |
| Design decisions, final review verdicts, debugging that needs this conversation's history, back-and-forth with the user | stay in the main conversation | — |
| Reading one known file, a single grep | do it directly | — |

A subagent starts from zero, so for small lookups doing it directly is cheaper than delegating.

## Briefing a subagent

- Give it the goal, the file paths already known, what has been ruled out, and exactly what to return.
- Ask for conclusions with `file:line` references and short excerpts, never whole files.
- Split independent areas into separate subagents run in parallel instead of one large one.
- Don't switch the main conversation's model for a task: each model has its own prompt cache, so a switch re-reads the whole conversation uncached. If a whole task needs a different main model, say so and suggest a new session.

## When the task is done

- Before the final report, stop every background subagent, shell command and monitor this conversation started. Leave nothing running.
- Start a fresh subagent for new work instead of resuming an old one; a resumed subagent brings back all of its old context.
- End the final report by saying the objective is met and the session is safe to `/clear`. If work will continue later, write a handoff first (the `session-handoff` skill, where the project has one).
