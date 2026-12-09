# Adaptive routing

Use this reference only when configuring or executing multi-agent work. The policy is portable; adapters and model selection are runtime-specific.

## Discovery and opt-in

1. Inspect native agent/model listing, configuration or documented interfaces actually available in the current runtime, without making billable calls. If unavailable, ask the user for the supported options. Never extract credentials, install a plugin, sign in, or assume a subscription covers another runtime.
2. Determine which options can actually run as a delegated worker, which can accept a specific model, which can access the authorized workspace, and whether fresh independent contexts are possible. Treat unsupported or unverified capabilities as unknown.
3. If not already settled, present a short proposal naming the verified coordinator and worker choices (or explicitly unresolved slots), the work each will do, why separation helps, and the limits. Offer solo as the default alternative. Ask for consent once per applicable scope, not per routine operation within that approved scope.
4. A request to plan, compare or recommend agents is read-only. An explicit request to execute orchestration authorizes only the specified scope; external/paid use, extra spending, sensitive-data transfer and persistent configuration still need applicable authorization. Do not infer permission from a model being installed.

## Route by work, not by vendor

| Responsibility | Selection preference |
| --- | --- |
| Coordinator | Strong reasoning, planning, tool reliability and integration; may be the current agent |
| Exploration | Fast, economical read-only context gathering and precise evidence |
| Implementation | Best demonstrated fit for the language, task complexity and available tests |
| Specialist | Relevant capability, e.g. visual reasoning, security or debugging; only if needed |
| Verification | Deterministic tools first; fresh independent reviewer for distinct material risk |

No model is permanently assigned to a role. One model can fill several roles, and several agents can use the same model when supported. Separate sessions alone do not guarantee uncorrelated evidence. Prefer observed results on comparable tasks over marketing or assumed rankings. Do not dispatch a second model just to restate the coordinator's work.

## Budget and escalation

- Prefer already authorized included usage or local models where suitable; verify whether overage charges or shared quotas apply. Never assume zero marginal cost.
- Start with at most two concurrent workers unless a larger topology has a concrete justification and is approved. Bound packets, context, retries and, where supported, steps/time/token limits. Avoid recursive delegation by default.
- Use concise scoped inputs, reuse evidence and keep the coordinator responsible for decisions rather than duplicating all worker work. Do not resend whole repositories or sensitive data unnecessarily.
- Escalate when complexity, failed focused attempts or material risks justify a more capable model. Reassess after two unsuccessful repair attempts; do not automatically spend more. Stay within the authorized providers and envelope or ask before proceeding.
- Use runtime-enforced budgets or billing controls if available. Prompt instructions alone are not hard limits. If usage or pricing is unobservable, disclose that; do not claim savings, exact cost, or enforced caps.
- Evaluate total cost per accepted task (including coordinator, workers, retries and verification), correctness and latency against solo execution when measurements are available.

## Runtime fallback

Prefer documented native delegation with explicit model selection when supported. Examples of possible runtimes include OpenCode, Codex, Claude Code, Cursor and other coding environments; names do not imply interoperability or a particular feature. An external CLI or connector is optional, must be genuinely available, approved and used with supported authentication. Do not embed provider-specific commands or credentials in the portable skill.

If the runtime supports workers but not model selection, use only the approved available worker configuration and disclose the limitation. If no suitable worker is available, continue solo where acceptable or provide a portable handoff for a user-operated runtime. Do not pretend switching prompts changed the model. If independent evidence is mandatory and unavailable, stop at the appropriate human gate.

## Optional reusable preference

Reuse an explicit preference within its approved project/session scope. It may identify the mode (solo, ask, or authorized adaptive routing), allowed runtime/model IDs, role preferences, usage envelope, concurrency and escalation conditions. Store or modify persistent configuration only on request, never include secrets, and recheck capability and authorization when the environment changes. A user can override or revoke the preference at any time.
