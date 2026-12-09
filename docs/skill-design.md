# Skill design and efficiency

Updated 2026-12-09. Keep a short always-on baseline and load narrowly scoped workflows only when they change the work. A small direct edit should not incur a multi-stage planning process. One task contract, one verification plan, one final report. Use deterministic project checks for enforceable gates; instructions alone do not guarantee adherence.

Evidence informing this design:

- [OpenAI: Rethinking skills and prompts for GPT-6 Astra](https://developers.openai.com/blog/rethinking-skills-and-prompts-for-gpt-6-astra): compact activation descriptions, progressive disclosure and removal of obsolete instructions.
- [Anthropic: Claude Code best practices](https://code.claude.com/docs/en/best-practices): concrete verification, selective context, bounded sessions and proportionate planning.
- [Cursor: agent best practices](https://cursor.com/blog/agent-best-practices): distinguish persistent rules from task-specific skills.
- [Agent Skills specification](https://agentskills.io/specification): discovery metadata and on-demand supporting resources.
- [OpenAI: testing skills with evals](https://developers.openai.com/blog/eval-skills): measure behavior and efficiency, not just valid packaging.
- [Gloaguen et al., 2026](https://arxiv.org/abs/2602.11988): context files can increase inference cost and lower success in studied settings; [Lulla et al., 2026](https://arxiv.org/abs/2601.20404) found lower runtime and output tokens in a different setting. Results are not universal; measure locally.
- [Simon Willison: First run the tests](https://simonwillison.net/guides/agentic-engineering-patterns/first-run-the-tests/): baseline verification, particularly for existing behavior.
- [Community discussion on workflow by task size](https://www.reddit.com/r/ClaudeCode/comments/1wmax2u/whats_your_actual_claude_code_workflow_by_task/): anecdotal concern about disproportionate planning/review, not controlled evidence.

Maintain concise descriptions and bodies; avoid mandatory overlapping routes. Preserve safety and quality gates when trimming. Add durable rules only to address demonstrated recurring problems; use references for infrequent workflows. Follow [evaluation.md](evaluation.md) for behavioral tests. Static size budgets are maintenance guardrails, not measured token costs or proof of better outcomes.
