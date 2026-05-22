# Java/Quarkus Code Review Suite for Claude Code

A set of Claude Code subagents and a slash command that run structured, multi-dimensional code reviews on Java/Quarkus projects built with **Domain-Driven Design** and **Hexagonal Architecture**.

Instead of one prompt trying to judge everything at once, the suite splits review into three specialists — each with its own isolated context — and an orchestrator that fans out to all three and merges their findings into a single report.

| Component | Type | Reviews |
|-----------|------|---------|
| `hexagonal-boundary-reviewer` | subagent | Dependency direction, port/adapter placement, framework leakage into the domain |
| `maintainability-reviewer` | subagent | Readability and maintainability (naming, complexity, primitive obsession, exception handling, Quarkus idioms) |
| `docs-coverage-reviewer` | subagent | Javadoc on the public API, `package-info` coverage, and missing ADRs |
| `/review` | slash command | Orchestrates all three on the same target and produces one consolidated report |

All three subagents are **read-only** — they report findings and never modify your code.

## Requirements

- [Claude Code](https://docs.claude.com/en/docs/claude-code/overview) installed and working in your terminal.
- A Java/Quarkus project. The reviewers assume a Hexagonal/DDD layout and read your `CLAUDE.md` for project-specific conventions.

## Repository layout

```
.
├── README.md
├── agents/
│   ├── hexagonal-boundary-reviewer.md
│   ├── maintainability-reviewer.md
│   └── docs-coverage-reviewer.md
└── commands/
    └── review.md
```

## Installation

Claude Code discovers subagents in `.claude/agents/` and slash commands in `.claude/commands/`. You can install at **project scope** (committed to a repo, shared with your team) or **user scope** (available across all your projects).

### Project scope (recommended for teams)

From the root of the project you want to review:

```bash
mkdir -p .claude/agents .claude/commands
cp /path/to/this/repo/agents/*.md .claude/agents/
cp /path/to/this/repo/commands/review.md .claude/commands/
```

Commit the `.claude/` directory so the whole team gets the same reviewers.

### User scope (available everywhere)

```bash
mkdir -p ~/.claude/agents ~/.claude/commands
cp /path/to/this/repo/agents/*.md ~/.claude/agents/
cp /path/to/this/repo/commands/review.md ~/.claude/commands/
```

When a project-level and a user-level component share a name, the project-level one wins.

### Verify

Start Claude Code in your project and run:

```
/agents
```

You should see the three reviewers listed. Type `/` and you should see `review` in the command picker.

## Usage

### Full suite

Run the orchestrator from inside a Claude Code session:

```
/review
```

With no argument, it reviews your **uncommitted working-tree changes**. You can also point it at a target:

```
/review diff                                          # explicit working-tree diff
/review src/main/java/io/arrogantprogrammer/orders    # a package
/review OrderService.java                              # a single class
```

`/review` scopes the work, dispatches the three reviewers in parallel, and returns one report: a short verdict, cross-dimension agreements first, then findings organized by file and severity (Must fix → Should fix → Consider), each tagged with its dimension (`[boundary]`, `[maintainability]`, `[docs]`).

### A single dimension

You don't have to run the whole suite. Invoke any reviewer directly:

```
Use the hexagonal-boundary-reviewer subagent on the orders package.
Use the maintainability-reviewer subagent on OrderService.
Use the docs-coverage-reviewer subagent on the public API I just changed.
```

Claude Code will also auto-delegate to a reviewer when its `description` matches what you're doing (for example, after you modify a class).

## How it works

- **Orchestrator on Opus, workers on Sonnet.** `/review` runs on Opus to coordinate and synthesize; each subagent runs on Sonnet in its own isolated context. This keeps the per-dimension analysis focused and avoids the context contamination you'd get from one prompt juggling all concerns.
- **Parallel, isolated reviews.** Each reviewer gets a clean context window and looks for one class of issue, then the orchestrator merges the results — deduplicating overlap and surfacing places where two reviewers independently flag the same line (your highest-confidence findings).
- **Stay-in-your-lane discipline.** Each subagent defers issues outside its scope to the appropriate reviewer, so you don't get the same line reported three times.

## Customization

- **Tune with `CLAUDE.md`.** Every reviewer reads your `CLAUDE.md` first and quotes the exact rule when code violates it. Encoding your dependency rule, layer/package conventions, and `groupId` there as precise, quotable assertions sharpens all three reviewers at once and cuts false positives.
- **Change models.** Edit the `model:` field in any subagent's frontmatter (`opus`, `sonnet`, `haiku`, or `inherit`) or in `commands/review.md` to trade depth for cost.
- **Boundary vs. tactical DDD.** `hexagonal-boundary-reviewer` covers *structural* concerns only — dependency direction, layering, and framework leakage. Tactical DDD (aggregate invariants, entity-vs-value-object modeling, repository semantics) is intentionally out of its scope. If you maintain a separate DDD compliance reviewer, the two compose cleanly; otherwise add those rules to a fourth subagent.
- **Lock down tools (optional).** `review.md` ships without an `allowed-tools` restriction so the orchestrator can both read git state and dispatch the subagents. To restrict it, the safe set is the read-only tools plus `Bash(git:*)` plus your version's subagent-dispatch tool — confirm that tool's name in `/agents` before pinning it.

## Notes

These components are plain Markdown with YAML frontmatter — version them in git like any other source, review changes to them in PRs, and they'll behave identically in the terminal and in CI.
