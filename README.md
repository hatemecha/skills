# Skills

[Español](README.es.md)

Portable skills for working with coding agents (Codex, Cursor, OpenCode, and compatible runtimes). The goal is less unnecessary code and more verified behavior, not more process. This is a personal toolkit, not a community framework.

## Install

Requires Node.js and `npx`:

```bash
npx skills add hatemecha/skills --list
npx skills add hatemecha/skills -g --skill '*' -a codex -a cursor -a opencode
```

The global rules that instruct an agent to load the router are separate:

```bash
git clone https://github.com/hatemecha/skills.git
cd skills
python scripts/install_agent_rules.py          # preview only
python scripts/install_agent_rules.py --apply  # Codex + OpenCode
```

In Cursor, paste the User Rules manually: `python scripts/install_agent_rules.py --print-cursor`.

Full guide: [docs/installation.md](docs/installation.md).

## How it works

- Global rules provide the always-on minimum: scope, Git hygiene, evidence and safety.
- Clear local changes go directly to implementation; substantive work uses `engineering-workflow` and `engineering-discipline`.
- Specialists load only for a distinct need. For work that materially benefits from delegation, the agent may offer solo or multi-agent execution. Orchestration is opt-in, routes by available capability and approved cost, and requires no fixed model or provider.

## Catalog

| Skill | When it helps |
| --- | --- |
| [engineering-workflow](skills/engineering-workflow) | Route substantive or uncertain work |
| [engineering-discipline](skills/engineering-discipline) | Substantive changes: Git hygiene, project baseline, evidence and delivery |
| [open-source-engineering](skills/open-source-engineering) | Architecture, simplification, structural review |
| [systematic-debugging](skills/systematic-debugging) | Root cause, regressions, and failures |
| [test-strategy](skills/test-strategy) | Unit, integration, E2E, and conditional TDD |
| [anti-slop](skills/anti-slop) | Deliberate interfaces without generic AI patterns |
| [engineering-brainstorming](skills/engineering-brainstorming) | Ambiguous features, mechanics, and design |
| [orchestrating-engineering-agents](skills/orchestrating-engineering-agents) | Opt-in adaptive multi-agent workflows and cost-aware model routing |
| [context-handoff](skills/context-handoff) | Transfer real state between agents or sessions |
| [open-source-project](skills/open-source-project) | Licensing, publication, and releases |

## Development

```bash
python -m pip install -r requirements-dev.txt
python scripts/validate_skills.py
python -m unittest discover -s tests -v
```

MIT license.
