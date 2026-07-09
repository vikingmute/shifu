# shifu

An agent skill that decomposes complex tasks into self-contained specs for cheaper models to execute.

The idea: use your most capable model for the part where intelligence compounds — understanding the full task, judging decomposition boundaries, writing unambiguous specs — and hand execution to cheaper models. The skill never implements anything itself. The spec is the product.

```
you          →  /shifu                      (expensive model, plans)
plans/       →  001-add-auth-middleware.md   (self-contained specs)
other agent  →  implements, tests, ships    (cheap model, executes)
```

## Install

```bash
npx skills add vikingmute/shifu
```

Works in any agent that supports [Agent Skills](https://skills.sh) format. The specs it writes are plain markdown, so any agent (or human) can pick them up.

## Usage

```
/shifu <description>                        analyze → decompose → spec
/shifu quick <description>                  lightweight: fewer sub-tasks, less analysis
/shifu deep <description>                   exhaustive: fine-grained decomposition
/shifu execute <plan-id>                    dispatch a worker, review its output
/shifu execute <plan-id> --model <model>    use a specific model for the worker
/shifu execute all                          dispatch all ready specs in dependency order
/shifu execute all --model <model>          all specs, specific model
/shifu review <plan-id>                     critique and tighten an existing spec
/shifu status                               show state of all plans
/shifu reconcile                            verify done, unblock stuck, retire completed
```

## How to use

A typical run, start to finish:

1. Open your agent in the repo and run `/shifu add JWT authentication to this Express app`.
2. Shifu reads the repo, understands conventions, and presents a decomposition table — sub-tasks with dependencies, execution strategy, and effort estimates. Confirm what you want specced.
3. Specs land in `plans/` — one file each, plus an index with dependency order and status. Read them; they're meant to be reviewed.
4. Hand a spec to any agent ("implement plans/001-*.md"), or let shifu run it: `/shifu execute 001`. It dispatches a cheaper model, reviews the diff against the spec, and reports back with a verdict. Merging stays up to you.
5. Next session, run `/shifu reconcile` to clean up: verify what landed, refresh what drifted, unblock what got stuck.

## How it works

**Understand.** Maps just enough context for the specific task — repo structure, conventions, build/test/lint commands (these become verification gates in every spec). No unnecessary full-codebase audit.

**Decompose.** Breaks the task into ordered, dependency-aware sub-tasks. Each one gets an execution strategy:

| Strategy | When | How |
|----------|------|-----|
| **direct** | Sequential deps, low-risk changes, most tasks | Worker runs in current directory |
| **worktree** | High-risk refactors, parallel exploration | Worker runs in isolated git worktree |
| **explore** | Research, code analysis, information gathering | Read-only worker |

**Spec.** One file per sub-task, written for the weakest plausible executor:

- **Self-contained.** All context inlined: file paths, current-state code excerpts, repo conventions with exemplar snippets. No "as discussed above."
- **Verification gates.** Every step ends with a command and expected output. Done criteria are machine-checkable.
- **Hard boundaries.** Explicit in-scope and out-of-scope lists. STOP conditions instead of letting a small model improvise.

Each spec stamps the git commit it was written against for drift detection.

**Review.** After execution, shifu reviews the worker's output like a tech lead — re-runs done criteria, checks scope compliance, reads the diff. Verdict: approve, revise (max 2 rounds), or block and refine the spec.

## Works across agent environments

Shifu's execution strategies (direct / worktree / explore) are semantic — they automatically map to the right subagent API in each host:

| Strategy | Cursor | Codex | Claude Code |
|----------|--------|-------|-------------|
| direct | `generalPurpose` | `worker` | subagent |
| worktree | `best-of-n-runner` | `worker` (isolated) | subagent (worktree) |
| explore | `explore` (readonly) | `explorer` | read-only subagent |

You don't need to know the underlying API. To control cost, use `--model`:

```
/shifu execute 001 --model gpt-5.4-mini
/shifu execute all --model composer-2.5-fast
```

No subagent support? Shifu outputs specs as plain markdown files — copy-paste them into any agent session.

## What makes it different from [improve](https://github.com/shadcn/improve)

| | shifu | improve |
|---|---|---|
| **Scope** | Any complex task | Codebase auditing |
| **Starting point** | User's intent | Problem discovery |
| **Execution** | Adaptive (direct / worktree / explore) | Always isolated worktree |
| **Granularity** | Adapts to task complexity | 9 fixed audit categories |
| **Direction** | Bidirectional (build + fix) | Find problems → plan fixes |

Shifu is task-agnostic: building features, refactoring, migrations, research, documentation, debugging, or any complex work. It starts from what you want to do, not from what's wrong.

## Hard rules

- Never modifies source code itself. The only writes go to `plans/`.
- Never runs commands that mutate the working tree — read, search, and read-only analysis only.
- Never reproduces secret values. Locations and credential types only.
- Asked to implement? It declines and points at the spec.

## License

MIT
