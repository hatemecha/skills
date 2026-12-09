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

- Global rules instruct the agent to load `engineering-workflow` and apply `engineering-discipline` for implementation and project audits.
- `engineering-workflow` classifies intent and risk, then loads the relevant skills.
- Simple changes stay simple. Debugging, design, test strategy, review, and handoff are conditional.

## Catalog

| Skill | When it helps |
| --- | --- |
| [engineering-workflow](skills/engineering-workflow) | Entry point: pick a proportionate workflow |
| [engineering-discipline](skills/engineering-discipline) | Required lifecycle: Git hygiene, project baseline, evidence and delivery |
| [open-source-engineering](skills/open-source-engineering) | Scoped implementation, refactoring, and review |
| [systematic-debugging](skills/systematic-debugging) | Root cause, regressions, and failures |
| [test-strategy](skills/test-strategy) | Unit, integration, E2E, and conditional TDD |
| [anti-slop](skills/anti-slop) | Deliberate interfaces without generic AI patterns |
| [engineering-brainstorming](skills/engineering-brainstorming) | Ambiguous features, mechanics, and design |
| [orchestrating-engineering-agents](skills/orchestrating-engineering-agents) | Parallel work when risk justifies it |
| [context-handoff](skills/context-handoff) | Transfer real state between agents or sessions |
| [open-source-project](skills/open-source-project) | Licensing, publication, and releases |

## Development

```bash
python -m pip install -r requirements-dev.txt
python scripts/validate_skills.py
python -m unittest discover -s tests -v
```

MIT license.
