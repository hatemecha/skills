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

- Las reglas globales mantienen la base obligatoria: alcance, Git, evidencia y seguridad.
- Los cambios locales y claros van directo a implementación; el trabajo sustancial usa `engineering-workflow` y `engineering-discipline`.
- Las skills especializadas se cargan solo si aportan algo distinto. Cuando delegar aporta un beneficio concreto, el agente puede ofrecer ejecución individual o multiagente. La orquestación es opcional, se adapta a las capacidades disponibles y al coste autorizado, y no exige un modelo ni proveedor fijo.

## Catálogo

| Skill | Cuándo ayuda |
| --- | --- |
| [engineering-workflow](skills/engineering-workflow) | Enrutar trabajo sustancial o incierto |
| [engineering-discipline](skills/engineering-discipline) | Cambios sustanciales: Git, base del proyecto, evidencia y entrega |
| [open-source-engineering](skills/open-source-engineering) | Arquitectura, simplificación y revisión estructural |
| [systematic-debugging](skills/systematic-debugging) | Causa raíz, regresiones y fallas |
| [test-strategy](skills/test-strategy) | Verificación unitaria, integración, E2E y TDD condicional |
| [anti-slop](skills/anti-slop) | Interfaz con criterio, sin patrones genéricos de IA |
| [engineering-brainstorming](skills/engineering-brainstorming) | Features ambiguas, mecánicas y diseño |
| [orchestrating-engineering-agents](skills/orchestrating-engineering-agents) | Orquestación multiagente opcional y selección de modelos según capacidad y coste |
| [context-handoff](skills/context-handoff) | Transferir estado real entre agentes o sesiones |
| [open-source-project](skills/open-source-project) | Licencias, publicación y releases |

## Desarrollo

```bash
python -m pip install -r requirements-dev.txt
python scripts/validate_skills.py
python -m unittest discover -s tests -v
```

Licencia MIT.
