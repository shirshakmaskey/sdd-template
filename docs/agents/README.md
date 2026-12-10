# Agents — Specialized Subagent Definitions

> Subagent definitions for task delegation. Each agent has a focused responsibility, allowed tools, and specific skills it can invoke.

## How Agents Work

Agents are definitions that the orchestrator (main Claude session or Antigravity) can delegate tasks to. Each agent runs with limited scope and returns results.

- **Claude Code:** Agents are copied unchanged to `.claude/agents/` and invoked via subagent delegation. Each file starts with Claude Code frontmatter (`name`, `description`, `model`, `effort`, and for explore also `tools`, `omitClaudeMd`, `autoCompactWindow`). Keep it when copying: Claude Code reads the model from there, and silently ignores misspelled fields, so a typo makes the agent run on the main conversation's model
- **Antigravity/Gemini:** Agent definitions serve as reference for the main agent's delegation patterns
- **Cursor:** Agent definitions are referenced in task planning

## Agent Index

### Engineering Agents

| Agent | Responsibility | Delegated Skills |
|-------|---------------|-----------------|
| [planner](planner.md) | Feature planning & task breakdown | plan-feature, deep-research |
| [architect](architect.md) | System design decisions | api-design, backend-patterns |
| [tdd-guide](tdd-guide.md) | Test-driven development | tdd-workflow, e2e-testing |
| [code-reviewer](code-reviewer.md) | Quality & security review | code-review, security-review |
| [security-reviewer](security-reviewer.md) | Vulnerability analysis | security-review |
| [build-resolver](build-resolver.md) | Build error resolution | debug, verification-loop |
| [e2e-runner](e2e-runner.md) | E2E test execution | e2e-testing, verification-loop |
| [refactor-cleaner](refactor-cleaner.md) | Dead code cleanup & refactoring | continuous-learning |
| [doc-updater](doc-updater.md) | Documentation sync | wrap-up, update-documentation |
| [db-engineer](db-engineer.md) | Database operations | database-migration, build-db |
| [frontend-engineer](frontend-engineer.md) | Frontend development | frontend-patterns |
| [explore](explore.md) | Read-only code search (replaces Claude Code's built-in Explore) | — |

### Operations Agents

| Agent | Responsibility | Delegated Skills |
|-------|---------------|-----------------|
| [session-manager](session-manager.md) | Context & memory management | strategic-compact, session-handoff |

### Business Agents

| Agent | Responsibility | Delegated Skills |
|-------|---------------|-----------------|
| [business-strategist](business-strategist.md) | Market research, positioning, fundraising, GTM content | market-research, competitive-analysis, product-capability, brand-discovery, brand-voice, investor-materials, content-engine |

## Model and Effort

Each agent's frontmatter sets the model it runs on, so delegated work doesn't default to the main conversation's model. When to delegate at all is in `docs/rules/subagent-routing.md`.

| Model and effort | Agents | Why |
|------------------|--------|-----|
| Opus, `high` | planner, architect, code-reviewer, security-reviewer, db-engineer | Design and review judgment; migrations touch production data |
| Sonnet, `high` | frontend-engineer, tdd-guide, build-resolver, refactor-cleaner, business-strategist | Everyday implementation and research |
| Sonnet, `medium` | e2e-runner, doc-updater, session-manager | Running, summarizing and syncing |
| Sonnet, `medium` | explore | Code search. Read-only, compacts at ~900K tokens instead of earlier, and skips the project instruction files to save tokens on every run. Claude Code's built-in Explore runs on Opus. |

## Agent Design Principles

1. **Single responsibility.** Each agent does one thing well.
2. **Explicit scope.** Define what the agent should and should NOT do.
3. **Skill-based.** Agents execute skills — they don't freestyle.
4. **Sandboxed permissions.** Agents only have access to tools they need.
5. **Report back.** Agents return structured results to the orchestrator.
