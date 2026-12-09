# Project baseline and quality gates

Use this only for project creation, an explicitly requested baseline upgrade or a repository audit. Start with existing conventions and avoid replacing a working setup.

## New projects

Establish the smallest useful foundation for the actual stack:

- A Git repository with a clear initial state, sensible ignore rules, and no committed credentials or machine-specific artifacts.
- A short README: purpose, prerequisites, setup, run and verification commands.
- A minimal project instruction file (for example AGENTS.md where supported): architecture boundaries, actual check commands, project-specific invariants, prohibited operations and links to durable decisions. Do not copy every skill into it.
- Reproducible dependencies where the ecosystem supports lockfiles, documented runtime versions and a safe configuration example without secrets.
- A meaningful executable check path for behavior and build/static checks as appropriate. Do not add a framework simply to have tests.
- For shared or deployed projects, propose or configure CI and required branch checks when authorized. Use least-privilege CI permissions, safe credentials and trusted, pinned workflow dependencies where practical.

Implement only what the project needs. Local throwaway prototypes do not need release automation or elaborate architecture. Mark intentionally deferred work rather than generating empty scaffolding.

## Existing projects

Audit first, read-only unless implementation is authorized. Identify: Git state, how to run and verify, architecture and contracts, dependencies and secrets, risky paths, CI/deployment and recovery. Report prioritized findings with evidence. Preserve existing history. Establish a known baseline and characterization tests before changing poorly understood behavior. Improve in small reversible slices; never rewrite the whole system just to adopt a convention.

## Enforcement ladder

1. Agent instructions and this skill: judgment and a shared workflow. They are not a security boundary.
2. Project check commands: deterministic feedback available locally to humans and agents.
3. Optional hooks: fast local feedback. Hooks can be bypassed; do not treat them as enforcement.
4. CI plus required checks and branch protection where supported: prevent integration when required evidence fails. A CI run alone does not prevent a merge.
5. For production: appropriate deployment approvals, permissions, monitoring, backups and tested recovery. Use environment-specific controls.

Do not install global hooks, change branch protection, credentials, production resources or CI permissions without explicit approval. Use project-specific commands and verify that controls actually run. Never introduce a universal stack-specific gate or silently bypass an existing one.

## Context and agent budget

Use the shortest relevant context: project rules, affected interfaces, nearby tests, specific logs and acceptance criteria. Keep durable decisions in the repository, not solely in chat. Use fresh sessions or handoffs when the context has drifted. Use multiple agents or expensive models only when the task benefits and authorization permits; isolate concurrent edits by branch/worktree, define ownership and integrate centrally. Do not delegate merely to satisfy a checklist.

## References for maintainers

- [Pro Git](https://git-scm.com/book/en/v2)
- [AGENTS.md](https://agents.md/)
- [Claude Code best practices](https://code.claude.com/docs/en/best-practices)
- [Agentic Engineering Patterns](https://simonwillison.net/guides/agentic-engineering-patterns/)
- [GitHub protected branches](https://docs.github.com/en/repositories/configuring-branches-and-merges-in-your-repository/managing-protected-branches/about-protected-branches)

These resources describe techniques, not mandatory architecture or vendor dependencies.
