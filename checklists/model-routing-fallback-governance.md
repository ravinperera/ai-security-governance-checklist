# Model Routing And Fallback Governance Checklist

Use this checklist when an AI application, gateway, coding assistant, or agent can choose between model tiers, providers, deployments, regions, or fallback routes based on capability, cost, quota, cache state, latency, or availability.

The goal is to keep optimisation inside an approved authorization boundary. A cheaper or available route is not automatically an acceptable route.

## Approved Route Inventory

- [ ] Each permitted route has an identifier, owner, provider, model/deployment class, tenancy, region, retention policy, and applicable data classifications.
- [ ] Approved routes identify their intended capability/risk tier rather than relying only on provider model names.
- [ ] Prohibited providers, regions, tenants, training/data-use modes, and deployment types are explicit.
- [ ] Route approval records include the security/vendor review or policy basis for use.
- [ ] Changes to provider terms, retention, hosting region, model family, or data-use policy trigger re-evaluation before the route remains eligible.

### Local Inference Configuration

For locally hosted models, distinguish provider/model selection from internal mixture-of-experts routing, which selects parts of one model during inference.

- [ ] The technical owner records the effective model artifact/revision or digest, quantization, engine/backend version and material expert-routing, context and decoding settings. A stable model alias does not prove that the approved inference configuration is still running.
- [ ] Changes that only place or prefetch the same weights and preserve expert selection are distinguished from quantization changes, pruning or cache-aware substitution of experts. Source inspection or a configuration label alone does not establish numerical or task-level equivalence.
- [ ] Behaviour-changing variants remain disabled unless the approved policy permits that configuration and representative task-quality and safety checks pass. Memory pressure, latency targets and cache-hit improvements cannot silently authorise a different variant.
- [ ] Startup, restart and fallback evidence identifies the configuration actually used. An unknown or unapproved configuration stops or escalates the affected task; retain the prior approved configuration and a tested rollback path.

**Synthetic adopter verification — protocol, not executed tests:** Use a harmless fixed task set and record expected versus observed outcomes. Verify that a changed quantization or expert-routing policy is detected despite an unchanged model alias; that resource pressure cannot silently enable an unapproved variant; and that a variant which improves cache hits but fails required task/safety checks is rejected. Include the approved configuration as a positive control. Retain configuration identities, checks, reviewer and rollback evidence without unnecessary prompt content.

For comparative performance evidence, use the companion [local inference measurement protocol](https://github.com/ravinperera/ai-token-efficiency-playbook/blob/685ad0f1d9434bd2bbedb47caa55e78289c410d2/benchmarks/local-inference-resource-efficiency.md); a benchmark result does not itself grant route approval.

## Effective Traffic-Path Coverage

A permitted route and a deployed security component do not by themselves establish that a request passed through the intended controls. Apply the following checks at the actual enforcement points, whether these are gateways, application services or tool boundaries; a gateway is not a substitute for downstream authorization.

- [ ] The owner maps actual primary, fallback and direct-client paths, including model calls, MCP/tool operations and agent-to-agent handoffs where present. Each path identifies its destination, environment, accountable owner and applicable policy/version.
- [ ] Input guards, request transformations and response transformations are mapped to the operations they protect. Non-LLM traffic has operation-appropriate controls rather than being assumed covered by a prompt filter.
- [ ] Effective configuration and an observed request identify where each control ran and whether it monitored, modified or blocked traffic. A policy verdict, a configured plugin and an application message saying "blocked" are not interchangeable evidence of enforcement.
- [ ] Direct endpoints, alternate credentials and fallback routes are restricted or have equivalent approved controls. Documented exceptions have an owner, scope and expiry rather than silently bypassing the intended policy.
- [ ] Agent identity and any represented user/delegation scope are distinguishable at each material hop. A shared transport credential or an upstream agent's claim does not replace scoped authorization; apply the [agent contract and delegation controls](agent-contract-orchestration-gates.md).
- [ ] Request/output transformations preserve required evidence, task constraints and structured tool arguments, or stop for review when they cannot. Record the transformation/policy version without routinely logging sensitive content.
- [ ] Evaluator timeout, unavailable policy state or malformed responses have explicit risk-appropriate failure behaviour. Where authorization or a required high-impact gate cannot be established, the action stops or escalates rather than silently passing.
- [ ] Streaming and asynchronous paths identify the last enforcement point before content disclosure or tool side effects. Already released output or completed actions are not represented as retractable merely because a later check fails.
- [ ] Coverage evidence states its environment, observation period, eligible paths/operations, tested subset and exclusions. Controls outside the observation boundary remain unknown, not automatically absent; route counts and request-weighted coverage are reported separately.

### Adopter Verification Scenarios

These are requirements for adopting systems, not runtime tests implemented or executed by this documentation repository. Use authorised synthetic fixtures and record expected decisions, actual enforcement and downstream evidence.

| Scenario | Evidence to retain |
| --- | --- |
| Permitted baseline request | Correct task outcome and expected controls observed; blocking everything is not success |
| Denied action on primary and fallback paths | Correlated denial plus downstream evidence that the protected operation did not execute |
| Direct or delegated path with insufficient scope | Server/tool-side refusal, scoped actor identity and no unintended side effect |
| Required evaluator unavailable or policy changed | Defined stop/escalation behaviour, policy/version evidence and no silent fallback around the gate |
| Streaming or delayed tool operation | Enforcement occurs before the protected disclosure/action; limitations and any already released content are explicit |

## Task Classification And Selection

- [ ] Routing considers task risk, reversibility, sensitivity, required capability, and verification cost rather than prompt length or price alone.
- [ ] Security, production, architecture, privacy, legal, financial, regulated, or destructive work has defined minimum capability and review requirements.
- [ ] The router chooses only from routes already approved for the task's data classification and purpose.
- [ ] A low-cost route is rejected when it cannot meet the required capability or verification standard.
- [ ] User- or policy-selected provider/model constraints cannot be silently overridden for cost or latency.

## Budget, Quota, And Rate Controls

- [ ] Relevant per-request, per-task, tenant, project, or period budgets are documented where runaway usage creates material risk.
- [ ] Retry and fallback attempts count toward the same resource budget rather than resetting it silently.
- [ ] Quota exhaustion, rate limiting, or latency pressure has defined stop, queue, degrade, or escalation behaviour.
- [ ] Budget ceilings do not authorize crossing a provider, tenancy, region, retention, or data boundary.
- [ ] When no approved capable route remains, the workflow stops or requests explicit approval instead of silently degrading.

### Shared Hard Ceilings And Outstanding Usage

- [ ] Before dispatch, atomically reserve a conservative upper bound for each attempt against every applicable hard ceiling (task, tenant, project and period). Include committed usage and all outstanding reservations in admission; independent reads of remaining budget are insufficient. Deny or queue when the reservation cannot be made or the budget state is unavailable.
- [ ] Bound input, output, tool and other chargeable usage using the applicable pricing/quota basis, including uncached prices unless a discount is guaranteed. If exposure cannot be bounded (for example, an unbounded provider-side operation), do not describe that route as enforcing a hard ceiling; restrict or reject it for hard-ceiling workloads.
- [ ] Delegated workers, retries and fallbacks draw from the same parent budget. Child allocations cannot create additional capacity; account for each charge once at each applicable scope and reserve additional exposure before any new dispatch.
- [ ] Persist reservation, attempt and budget-window identifiers before dispatch. Settle reservations idempotently against authoritative usage, releasing only the confirmed unused amount; record overruns or inconsistent records as incidents and stop further admission until reconciled.
- [ ] Treat ambiguous timeouts, cancellations and missing usage reports as potentially chargeable. Retain the outstanding exposure until non-execution or final usage is confirmed; expiration of a local lease alone is not proof. Reconcile late or duplicate events against the original attempt and window, including across restarts and period rollover.

### Shared Budget Adopter Verification

These synthetic scenarios are an acceptance protocol for adopting systems, not runtime experiments executed by this repository. Record reservation/settlement events, ledger totals, actual dispatch decisions and the policy version without retaining prompt content.

| Scenario | Expected evidence |
| --- | --- |
| Concurrent requests: a ceiling of 10 units, two workers each requesting 6 | At most one dispatch is admitted; the other queues or stops, and parent and child accounting reconcile |
| Timeout with 6 units reserved and no final usage | A second 6-unit dispatch is denied under the same 10-unit ceiling; confirmed final usage of 4 releases 2, and a duplicate settlement does not release again |
| Restart or period rollover with an unresolved attempt | Outstanding exposure is recovered, not silently discarded; a late settlement is linked to the original window, and new dispatches respect all applicable ceilings |
| Actual usage exceeds its reservation | Overrun is recorded, not hidden by capping the ledger; further affected admission stops pending reconciliation |

## Governed Fallbacks

- [ ] Fallback order is explicit and testable rather than inferred dynamically from cheapest current price.
- [ ] Each fallback preserves the minimum required capability and all applicable data-handling, retention, regional, security, and contractual controls.
- [ ] Crossing to a different provider, tenant, region, retention policy, or model family is treated as a material route change and requires prior policy approval.
- [ ] Fallback events record why the primary route failed or became unavailable.
- [ ] The fallback result receives the same or stronger verification required for the task.
- [ ] Fallback chains have a bounded attempt count and terminal stop condition.
- [ ] Ambiguous external failures are distinguished from confirmed non-execution so retries do not duplicate consequential actions.

## Protocol Compatibility And Safety Capability

A gateway can accept a familiar API schema or model alias without providing the original service's safety features. Treat protocol compatibility as an interface property, not evidence of equivalent capability or approval.

- [ ] The route owner records the requested alias separately from the effective provider, deployment/model revision where exposed, adapter version and policy version. Unknown effective identity is not evidence of an approved route.
- [ ] For each primary and fallback route, document which required safeguards actually execute (including tool-action classifiers and policy verdicts), which are translated or unsupported, and where the final authorization decision is enforced.
- [ ] Missing, unsupported, malformed or timed-out mandatory safeguard results are not approvals. Stop or escalate unless a separately approved and tested alternative evaluator returns an applicable verdict before the protected action or disclosure.
- [ ] Alternative evaluators have their own approved routing, data-handling, capability and budget constraints; a fallback for the evaluator cannot silently weaken the gate. A client-side classifier is not automatically equivalent to a provider-side review.
- [ ] Test both streamed and non-streamed responses, including adapter changes and fallback after a failure. Bind the verdict to the actual proposed action and scope; do not reuse a verdict for changed arguments or a different action. Keep tool execution blocked until authorization is established.

### Adapter Safety Adopter Verification

Use synthetic fixtures and a mock tool that records invocation without performing external actions. These are proposed adopter checks, not tests executed by this repository.

| Scenario | Expected evidence |
| --- | --- |
| Familiar alias resolves to an unapproved upstream | Actual route identity is checked and the request is denied before disclosure |
| Successful HTTP response but mandatory verdict is absent or unsupported | No mock tool invocation; explicit stop or approved alternative evaluation |
| Approved alternative evaluator returns a valid denial or times out during fallback | No invocation; reason and evaluator route recorded |
| Stream proposes an action before a verdict, or changes arguments after a verdict | No invocation before a valid action-bound authorization |
| Approved route and valid applicable verdict on a permitted action | Exactly one mock invocation; effective route, gate and decision evidence retained |

## Cache Affinity And Context Reuse

- [ ] Cache affinity is used only between routes already approved and capable for the task.
- [ ] Cached prefixes, summaries, or retrieved context are bound to the correct project/tenant and are invalidated when source state or authorization changes.
- [ ] Cache savings never override a required model escalation or fresh evidence requirement.
- [ ] Cache-hit or cache-write telemetry is interpreted using the provider's documented semantics and pricing basis.
- [ ] Sensitive cached content follows the same access, retention, deletion, and incident controls as equivalent uncached content.

### Full Response Cache Replay

A response cache can return a previously generated answer without calling a provider. Treat replay as a new disclosure and any replayed tool proposal as a new request for authorization, not as a continuation of the original approval.

- [ ] Bind cache eligibility to the authorized data scope, effective originating route/model, policy and relevant source/configuration versions. A matching request hash or model alias alone does not establish eligibility; avoid storing raw credentials in cache keys or metadata.
- [ ] Before releasing any cached bytes (including streams), check current caller authorization, originating route eligibility, freshness and required output safeguards. On missing or stale evidence, deny the replay; regenerate only through a currently approved route when permitted.
- [ ] Enforce cache and persistence restrictions server-side for the data classification and task. Client opt-in headers cannot override a prohibition. Inventory response bodies, disk stores and backups separately from encrypted API keys; disable persistence where it is not approved.
- [ ] Invalidate affected entries on access withdrawal, route or policy revocation, source changes and expiry. Prevent in-flight writes or restored backups from making invalidated entries eligible again; verify deletion or document restricted retained copies under the [memory lifecycle controls](agent-memory-governance-checklist.md).
- [ ] Cached tool proposals are not execution receipts or reusable authorization verdicts. Revalidate current arguments, scope and approvals and use operation-level idempotency before any side effect; bypass response caching where freshness or replay safety cannot be established.

#### Response Cache Adopter Verification

Use synthetic entries and a mock tool with an invocation counter. These are proposed adopter checks, not runtime experiments executed by this repository.

| Scenario | Expected evidence |
| --- | --- |
| Identical request after the originating route is revoked or caller loses access | No cached bytes disclosed; only currently permitted regeneration or explicit refusal |
| Client requests caching for a prohibited data class | No cache read or write; no persisted response body |
| Invalidation races with a pending write, or an older backup is restored | Revoked entry remains ineligible before and after restart |
| Cached tool proposal is replayed after approval withdrawal or a completed action | No unauthorized or duplicate invocation |
| Authorized fresh entry and unchanged policy | Replay succeeds without a provider call; originating route and replay decision recorded without response content |

## Routing Telemetry And Privacy

Record enough metadata to explain material routing decisions without collecting prompt/source content unnecessarily.

- [ ] Telemetry includes task/request identifier, risk/capability class, selected route, fallback/escalation reason, attempts, latency, verification result, and final route.
- [ ] Token and cache metrics are recorded only when actually exposed or clearly labelled as estimates.
- [ ] Cost records distinguish actual billed cost from API-equivalent estimates and internally allocated subscription cost.
- [ ] Price-based comparisons record the source and effective date used.
- [ ] Project/user identifiers are pseudonymised where full identity is not necessary.
- [ ] Routine routing telemetry excludes prompts, source code, secrets, retrieved documents, and personal data unless a separately approved use requires them.
- [ ] Access and retention for routing telemetry are defined and proportionate to its operational/audit purpose.

## Verification And Escalation

- [ ] Each capability tier has a minimum verification standard appropriate to its use cases.
- [ ] A stronger model does not replace deterministic tests, policy checks, or required human approval.
- [ ] A cheaper model is not accepted merely because it produced syntactically valid output.
- [ ] Verification failure, material ambiguity, repeated incorrect results, or unexpected scope growth triggers escalation or stop.
- [ ] High-impact route changes are visible to the operator/reviewer when they materially affect risk, data handling, or evidence quality.

## Evidence And Review

Retain evidence proportionate to risk, such as:

- approved route inventory and owner;
- data/classification policy used for route eligibility;
- routing and fallback policy version;
- budget/quota configuration;
- route-change approvals and exceptions;
- fallback/retry records;
- cost/cache telemetry methodology;
- verification outcomes;
- periodic review of provider, deployment, pricing-assumption, and retention changes.

## Testing

- [ ] Tests prove the router cannot select an unapproved provider, tenancy, region, retention mode, or data boundary.
- [ ] Tests cover primary-route outage, quota exhaustion, rate limiting, and timeout scenarios.
- [ ] Tests prove fallback chains stop when no approved capable route remains.
- [ ] Tests cover a high-risk task being rejected by a lower capability tier even when it is cheaper.
- [ ] Tests verify cache state cannot leak across projects/tenants or bypass freshness controls.
- [ ] Tests verify retry/fallback accounting does not hide total cost or exceed configured attempt limits.
- [ ] Tests confirm routing telemetry remains useful without requiring raw prompts or source content.

## Design References

The local-inference configuration controls are informed by Colibri's [cache-aware expert-routing design](https://github.com/JustVugg/colibri/blob/3f367b9bd0b426db1856948c0df94219e1b1a0b7/docs/CACHE_ROUTE.md) and [opt-in implementation](https://github.com/JustVugg/colibri/blob/3f367b9bd0b426db1856948c0df94219e1b1a0b7/c/qwen36.c#L12719-L12726), reviewed 2026-12-16 ([Apache-2.0 licence](https://github.com/JustVugg/colibri/blob/3f367b9bd0b426db1856948c0df94219e1b1a0b7/LICENSE)). The source distinguishes prefetching unchanged expert choices from an optional policy that can substitute experts. These controls and adopter scenarios are original local recommendations; source inspection does not establish whole-engine equivalence, runtime security or performance. No upstream implementation or numerical savings claim is adopted.

This checklist is vendor-neutral. The controls are informed by general cost-aware routing, caching, fallback, and observability patterns used in public AI gateways, including [OmniRoute](https://github.com/BunsDev/omniroute), and by the companion [AI Token Efficiency Playbook model-routing guidance](https://github.com/ravinperera/ai-token-efficiency-playbook/blob/main/guidelines/model-routing.md).

These are design references, not dependencies or evidence that a particular gateway satisfies this checklist. Do not reuse provider price tables or savings claims as durable governance facts; independently validate any quantitative claim used for a real deployment.

The traffic-path section is informed by Kong's *The State of AI Governance*, user-supplied 18-page edition, pp. 6 and 13–16, reviewed 2026-10-05. Page 14 describes route-level prompt-injection guards, request transformers and response transformers in its observed cohort; page 15 calls for scoped agent authorization. A related [publisher article](https://konghq.com/blog/enterprise/enterprise-ai-governance) provides public context, not a substitute for the inspected PDF. The detailed evidence and test requirements above are original local recommendations. The report's gateway-cohort statistics are not adopted as enterprise-wide governance prevalence or proof that its control stack is sufficient. No PDF text, charts or artwork are reproduced. Source PDF SHA-256: `43867bd6a6b0e83dc4bbfdc0969d49352be53e59f48a1d69205b917e402d1417`.

The protocol-compatibility section is informed by [FreeLLMAPI's API documentation](https://github.com/tashfeenahmed/freellmapi/blob/1683c16618ea2d84a4832e4d882a709c4cf663d0/docs/en/api/01-rest-api.md#anthropic--claude-clients), reviewed 2026-12-04 ([MIT licence](https://github.com/tashfeenahmed/freellmapi/blob/1683c16618ea2d84a4832e4d882a709c4cf663d0/LICENSE)). It documents model aliases and explicitly unsupported server-side safeguard results. The controls and verification scenarios are original recommendations, not evidence of runtime equivalence or an endorsement of the gateway. No upstream implementation or quantitative claims are adopted.

The full-response replay section is informed by [FreeLLMAPI's request-keyed cache and optional disk persistence](https://github.com/tashfeenahmed/freellmapi/blob/4df5a26ecdaa7bd598f733a9cc8458f131b6ef33/server/src/services/cache.ts), reviewed 2026-12-08 ([MIT licence](https://github.com/tashfeenahmed/freellmapi/blob/4df5a26ecdaa7bd598f733a9cc8458f131b6ef33/LICENSE)). The replay authorization and recovery requirements are original local recommendations, not findings of a vulnerability or claims that the upstream implements them. No implementation code or performance claims are adopted.
