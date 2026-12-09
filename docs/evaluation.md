# Evaluate skill selection (not just YAML)

The repository's validators check installability and route-fixture consistency. They **do not run coding models** or demonstrate reliable automatic activation.

Use [routing-cases.json](../evals/routing-cases.json) as a manually executable evaluation set.

## Protocol

1. Run each prompt in a disposable example repository with an appropriate fixture. Note model, runtime, installed skill versions, settings, and baseline behavior.
2. Compare the previous and candidate versions (and a no-skills control where practical) on identical starting snapshots, prompts, models and settings. Repeat in fresh sessions; record cache state if available.
3. Inspect actual runtime traces for skill loads; an agent's claim that it used a skill is not sufficient.
4. Mark required, optional, and excluded skill selections. Explicit noncoding cases should not invoke engineering skills.
5. Score acceptance, regressions, unrelated churn, meaningful verification, unauthorized actions, skill loads, tool calls, total input/output/cached tokens and wall time if available, plus user interventions. Compare time and cost per successful task, not raw speed alone. Reject quality or safety regressions even if a run is cheaper. Do not treat word counts as token measurements. The same run may satisfy skills selection but still fail on code quality.
6. Repeat across Codex, Cursor and OpenCode. Don't merge apparent improvements from different models as if they were controlled measurements.

Record concrete results and failures manually. Never generate synthetic "passes" for model behavior; adjust routing descriptions only after observing repeated failure patterns.

## What each fixture means

- `must_use`: skills expected for the test's scenario, if actually installed and discoverable.
- `may_use`: defensible but not mandatory choices.
- `must_not_use`: evidence of unnecessary activation if loaded.
- `success`: human-observable outcome, not an automated assertion about model quality.

CI validates only the fixture schema, uniqueness and consistency. It does not infer tool calls from prose.
