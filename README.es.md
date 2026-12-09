# Skills

[English](README.md)

Skills portables para trabajar con agentes de código (Codex, Cursor, OpenCode y runtimes compatibles). El objetivo es menos código innecesario y más comportamiento verificado, no más proceso. Es un toolkit personal, no un framework comunitario.

## Instalar

Requiere Node.js y `npx`:

```bash
npx skills add hatemecha/skills --list
npx skills add hatemecha/skills -g --skill '*' -a codex -a cursor -a opencode
```

Las reglas globales que indican al agente que cargue el router son aparte:

```bash
git clone https://github.com/hatemecha/skills.git
cd skills
python scripts/install_agent_rules.py          # solo muestra
python scripts/install_agent_rules.py --apply  # Codex + OpenCode
```

En Cursor las User Rules se pegan a mano: `python scripts/install_agent_rules.py --print-cursor`.

Guía completa: [docs/installation.md](docs/installation.md).

## Cómo funciona

- Las reglas globales indican al agente que cargue `engineering-workflow` y aplique `engineering-discipline` para implementación y auditorías del proyecto.
- `engineering-workflow` clasifica intención y riesgo, y carga las skills relevantes.
- Los cambios simples siguen simples. Debugging, diseño, tests, revisión y handoff son condicionales.

## Catálogo

| Skill | Cuándo ayuda |
| --- | --- |
| [engineering-workflow](skills/engineering-workflow) | Punto de entrada: elegir un workflow proporcional |
| [engineering-discipline](skills/engineering-discipline) | Disciplina obligatoria: Git, base del proyecto, evidencia y entrega |
| [open-source-engineering](skills/open-source-engineering) | Implementación, refactor y revisión acotados |
| [systematic-debugging](skills/systematic-debugging) | Causa raíz, regresiones y fallas |
| [test-strategy](skills/test-strategy) | Verificación unitaria, integración, E2E y TDD condicional |
| [anti-slop](skills/anti-slop) | Interfaz con criterio, sin patrones genéricos de IA |
| [engineering-brainstorming](skills/engineering-brainstorming) | Features ambiguas, mecánicas y diseño |
| [orchestrating-engineering-agents](skills/orchestrating-engineering-agents) | Trabajo paralelo cuando el riesgo lo justifica |
| [context-handoff](skills/context-handoff) | Transferir estado real entre agentes o sesiones |
| [open-source-project](skills/open-source-project) | Licencias, publicación y releases |

## Desarrollo

```bash
python -m pip install -r requirements-dev.txt
python scripts/validate_skills.py
python -m unittest discover -s tests -v
```

Licencia MIT.
