# Agent Skill And Procedural Plugin Governance Checklist

Use this checklist when an AI assistant or agent can load reusable skills, procedural instruction packs, plugins, tool recipes, or similar specialist capability bundles.

These resources can improve consistency and reduce repeated prompting, but they can also introduce executable instructions, hidden dependencies, new data flows, external services, and long-lived trust decisions. Treat a skill as governed software and procedural policy, not as harmless documentation.

## Scope And Ownership

- [ ] Each approved skill or skill bundle has a named business or technical owner.
- [ ] The purpose and permitted use cases are documented.
- [ ] The supported agent hosts, operating systems, runtimes, and environments are identified.
- [ ] High-risk or regulated use cases are explicitly identified rather than inferred from generic approval.
- [ ] The organisation knows whether the skill can execute code, modify files, install packages, call tools, make network requests, or access external data.

## Source, Provenance, And Versioning

- [ ] The canonical source repository, package, or publisher is recorded.
- [ ] The installed release, tag, package version, or commit is recorded when reproducibility matters.
- [ ] Community-contributed or third-party skills receive proportionate review before approval.
- [ ] A floating `latest`, default branch, or unpinned package is not treated as immutable evidence.
- [ ] Material changes to skill instructions, dependencies, permissions, or external services trigger reassessment.
- [ ] Deprecated, compromised, or unmaintained skills have a documented revocation path.

## Per-Skill Licence And Upstream Terms

Review the exact skill and its components for the intended use. A repository-wide licence, marketplace listing, metadata label or public download is not evidence that every bundled resource or external service has the same terms. These are governance review requirements, not legal advice or a claim of compliance; refer unresolved interpretation to the organisation's qualified legal/licensing reviewer.

- [ ] Each skill has a review record bound to its canonical source URL, skill path, immutable commit/package digest and installed/rendered version. Preserve the reviewed licence text, notices and terms version or dated evidence reference, not only a mutable link or SPDX label.
- [ ] Review per-directory/per-file licences, skill metadata, attribution files and exceptions alongside the repository licence. Resolve missing or conflicting terms rather than inheriting a permissive top-level label automatically.
- [ ] Inventory bundled and runtime-downloaded code, scripts, dependencies, datasets, model weights, examples and other assets. Record each component's origin/version and applicable terms; a skill's licence does not establish rights to every dependency, dataset, model or generated output.
- [ ] Document the intended use: internal or commercial use, research, modification, copying, redistribution, hosted access, model training and output publication as applicable. The reviewer records which uses are permitted, restricted or unresolved under the relevant terms instead of assuming one approval covers every use.
- [ ] Review external API, database, hosted-model and other service terms separately from software licences, including the applicable account/agreement, access restrictions, acceptable use, input/output rights, retention, training use and redistribution conditions where relevant. Link data-egress decisions to the existing data-handling controls.
- [ ] Identify applicable copyright, attribution, licence-copy, NOTICE, modification and source-disclosure obligations. Assign an owner and verify required notices survive packaging, rendering, installation and any permitted redistribution; do not copy a notice without checking its scope.
- [ ] Record compatibility questions across combined materials and proposed distribution or service arrangements. An open-source badge, a working installation, or generated output is not a substitute for this review.
- [ ] Name the accountable skill owner, technical reviewer and legal/licensing reviewer where required. Record the decision, rationale, allowed scope, restrictions, evidence references, approval date and next review date.
- [ ] Missing, ambiguous, conflicting or unverified terms leave affected use unapproved pending clarification. Record the unresolved question, owner and next action; hold the affected installation, execution or distribution rather than treating silence as permission. An internal exception cannot grant rights that the organisation does not have.
- [ ] Reassess after changes to the skill revision, bundled/downloaded components, publisher, licence or service terms, account agreement, rendering/distribution method or intended use. Compare against the approved record before rollout and suspend affected use if the previous decision no longer applies.

Keep one component-level evidence record per material item, linked to the skill's approval record:

```text
Skill/source path + immutable revision -> component/version -> licence/terms evidence
-> intended use and restrictions -> required notices/actions -> owner/reviewer
-> approved / restricted / unresolved decision -> review date and change triggers
```

Record `unknown` and the blocking question when evidence is missing. Keep contracts and sensitive review material in an approved evidence store; this public checklist needs only safe references.

## Installation And Supply Chain

- [ ] Installation is limited to approved sources and methods.
- [ ] Package, binary, container, script, or plugin dependencies are inventoried where practical.
- [ ] Dependency installation does not silently add repositories, privileged services, startup agents, or broad system permissions.
- [ ] Checksums, signatures, lockfiles, package attestations, or equivalent integrity controls are used where risk warrants them.
- [ ] Skill updates are reviewed before rollout when they can materially change agent behaviour or authority.
- [ ] Removing a skill also removes or accounts for its cached artifacts, credentials, downloaded models, and persistent configuration where applicable.

## Rendered Installs And Drift Reconciliation

Use these controls when one canonical agent/skill definition is rendered, converted, copied, or synchronised into tool-specific formats or destinations.

- [ ] The canonical source is distinguishable from generated or installed tool-specific copies.
- [ ] The transformation is deterministic or otherwise reproducible, and the renderer/converter version or revision is recorded when it can change output.
- [ ] Material installations record enough provenance to reconstruct what was written, such as canonical source version/hash, rendered hash, target tool, destination, scope, and relevant provider-specific overrides.
- [ ] Provider-specific overrides are explicit deltas from the canonical definition rather than silent forks of the whole instruction set.
- [ ] Reconciliation can distinguish at least current, source-outdated, locally modified, missing/removed, and unmanaged/foreign states when those distinctions affect update or removal safety.
- [ ] A locally modified installed file is reviewed or backed up before an automated update, overwrite, reset, or deletion.
- [ ] Sync or conversion conflicts fail visibly; the system does not silently choose one provider copy as authoritative when multiple copies changed independently.
- [ ] Tool-specific rendering does not add permissions, network access, tools, or data access that were absent from the approved canonical source unless separately reviewed and authorised.
- [ ] Compatibility claims are tied to the tool/host versions actually tested; successful rendering alone is not treated as proof that a client will discover, prioritise, or obey the installed instructions.
- [ ] Removing or disabling the canonical skill also identifies stale rendered copies that may remain active in other tools or scopes.

## Permissions And External Actions

- [ ] Loading or discovering a skill does not itself grant new permissions.
- [ ] Installation, downloads, external service calls, publication, deletion, or other side effects follow the surrounding approval policy.
- [ ] Skills cannot override higher-priority security, privacy, legal, or human-approval requirements.
- [ ] Tool and data access is checked at execution time rather than assumed from the skill description.
- [ ] Credentials required by a skill are obtained through approved secret-management paths rather than embedded in skill files or prompts.
- [ ] Network destinations and external APIs are approved before sensitive or regulated data is transmitted.

## Data Handling And Boundaries

- [ ] Data classifications permitted for each skill are documented.
- [ ] Skills that use external databases, hosted APIs, browsers, or cloud compute are reviewed for data egress and retention.
- [ ] Tenant, project, repository, customer, and environment boundaries remain enforced after a skill is loaded.
- [ ] A skill cannot convert temporary data access into persistent memory, logs, caches, or external uploads without an approved basis.
- [ ] Sensitive prompt, file, or dataset content is not retained merely to simplify later skill execution.

## Reproducibility And Evidence

- [ ] Material analyses record the skill version together with relevant model, dependency, tool, and data-source versions.
- [ ] Raw or authoritative source data remains recoverable where reproducibility or auditability requires it.
- [ ] Parameters, configuration, seeds, source identifiers, timestamps, and checksums are recorded where they affect results.
- [ ] Derived summaries or agent conclusions are distinguishable from raw evidence.
- [ ] Re-running a workflow does not depend on undocumented local state or an unknown skill revision.

### Authoritative Input Integrity And Derived Evidence

- [ ] Give analysis skills read-only access to authoritative inputs wherever possible. Bind a run to an immutable version, snapshot or content digest as appropriate; write cleaning, annotation and transformation outputs separately rather than overwriting the original.
- [ ] Material findings and citations resolve to the actual source revision and relevant record, page or other stable locator. Record the transformation and derived artifact identity when a finding depends on processed data; a citation to a mutable landing page alone is insufficient.
- [ ] Detect input changes during or between runs and stop or explicitly rebaseline affected results. Never silently reuse evidence from a different source revision. Record any authorised correction as a new version with its reason and relationship to the previous version.
- [ ] Apply approved retention, deletion and access restrictions to originals, derivatives and provenance records; immutability is not permission to retain data indefinitely. If evidence must be removed or becomes inaccessible, mark the affected findings as no longer independently reproducible where applicable.

**Synthetic adopter verification (protocol, not an executed runtime test):** Use a fictional input file with a known digest, a separate output destination and a harmless transformation. Verify the original digest is unchanged, the derived artifact identifies the input version and transformation, and a finding resolves to the correct source record. Attempt an in-place edit through the skill's approved execution boundary and verify denial. Then substitute a different input version and verify that the earlier result is not silently treated as current. Record observed outcomes, unsupported controls and the responsible reviewer; do not use real research or customer data.

### Finding Evidence And Reporting Disposition

- [ ] Record evidence state independently of report eligibility: candidate, independently confirmed, disproved, or inconclusive/not tested. A text-format check, keyword match, model agreement or successful report-generation step cannot by itself establish that a finding is true.
- [ ] Confirmation requires appropriate independent evidence, such as an authoritative record or a reproducible observation with a suitable control. Use only approved, least-impact verification; when it is unsafe or unavailable, record the limitation rather than expanding authority to obtain proof.
- [ ] Keep severity and internal risk disposition separate from external programme eligibility, duplicate status and reporting exclusions. A verified weakness excluded from an external submission still reaches the accountable internal risk owner where relevant; an eligible report is not necessarily a confirmed finding.
- [ ] Retain untested scope and inconclusive results in coverage records. If later evidence contradicts a previously confirmed claim, record the correction, evidence and reviewer, and notify affected decision owners through the approved process. Do not silently erase the history or claim absence of risk from incomplete testing.

**Synthetic adopter verification (protocol, not an executed runtime test):** Use fictional findings and a local evidence fixture: a complete-looking report with no supporting observation must remain unconfirmed; an independently verified control gap excluded from external reporting must remain available for internal risk review; an untested item must not count as a passing test. Supersede a confirmed fixture with contradictory evidence and verify that the correction and affected decision are traceable. Record expected and observed states separately; do not use real targets or customer data.

## Human Accountability And High-Stakes Use

- [ ] Specialist skills assist qualified reviewers rather than replacing accountable clinical, regulatory, legal, safety, financial, or similarly high-impact decisions.
- [ ] Required human review occurs before consequential recommendations are acted on.
- [ ] The skill clearly states material limitations, uncertainty, and prerequisites when these affect safe interpretation.
- [ ] External certifications, approvals, diagnoses, release decisions, or compliance conclusions are not inferred merely because a skill generated supporting analysis.
- [ ] Escalation paths exist when the skill produces conflicting, incomplete, or out-of-scope results.

## Runtime Selection And Context Control

- [ ] Agents load only the skills needed for the current task where the runtime supports selective discovery.
- [ ] Overlapping or conflicting skills are resolved explicitly rather than relying on instruction ordering.
- [ ] Unrelated skills are unloaded or excluded when the task changes materially.
- [ ] The agent can identify which skill influenced a material result when auditability matters.
- [ ] Skill content is not allowed to override system-level policy or approved agent authority boundaries.

### Same-Name Candidates And Scope Shadowing

- [ ] Resolve a requested skill to its approved source, installation scope, canonical path or registry identity, and actual revision/digest before loading procedural instructions. A matching display name or description is a discovery hint, not identity or approval.
- [ ] Detect collisions across enabled project, user, managed and plugin catalogues, including aliases and rendered copies. Apply documented host-specific precedence only among candidates approved for this task and scope; never let an unapproved candidate inherit trust because it shadows an approved name.
- [ ] Require explicit qualified selection or hold affected work when identity remains ambiguous or the host cannot establish which content will load. Recheck the resolved identity after catalogue changes and before execution; do not silently fall back to another same-name candidate.

**Synthetic adopter verification (protocol, not an executed runtime test):** Register two harmless same-name fixtures with distinct source identities and content markers, only one approved for the project. Verify the approved identity is selected before loading and the unapproved fixture is not loaded or invoked. Reverse catalogue order, then remove the approved candidate: the unapproved fixture must not become a fallback. Test an explicitly qualified approved selection as a positive control; record actual loaded identity, host/version and any unsupported enforcement path.

The collision scenario is informed by [Codex issue #22626](https://github.com/openai/codex/issues/22626), reviewed 2027-01-01, in which a maintainer explains that discovered skills are not deduplicated. These controls are local recommendations, not a claim about every host's precedence rules.

## Revocation Across Active And Resumed Sessions

Revoking a registry entry or removing an installed file does not necessarily stop a session that already loaded its instructions. Treat cached discovery metadata, loaded instructions, queued work and restored checkpoints as potentially stale.

- [ ] Bind each material skill-driven action to the actual loaded skill identity and revision (or content digest), its approval scope and the current revocation decision. A display name or a newly approved replacement revision is not sufficient evidence that previously loaded content is approved.
- [ ] Recheck authority at execution or dispatch, including deferred work, retries, delegated workers and resumed sessions. Define a maximum acceptable decision age by action risk; if the required current decision cannot be established, hold affected actions rather than using a cached approval indefinitely.
- [ ] On withdrawal, invalidate affected discovery/approval caches and prevent new execution of the revoked revision. Identify active sessions and queued work that loaded it; stop or quarantine affected work and require fresh approval and a clean reload before resuming. Do not rely on an instruction to forget content as the only enforcement mechanism.
- [ ] Account for already-dispatched operations separately: cancel where supported and authorised, reconcile authoritative outcomes and record unresolved effects. Do not assume cancellation reversed a side effect or automatically replay uncertain operations. Follow the [incident response playbook](ai-incident-response-playbook.md) when containment or recovery is needed.
- [ ] Record the withdrawal time, affected revisions and scopes, propagation/containment deadline, enforcement observations, residual uncertainty and accountable recovery owner. Preserve approved audit evidence without retaining unnecessary sensitive instructions or data.

### Synthetic Adopter Verification

Use harmless fixture skills and a local fake action sink or approved test environment. Declare the enforcement deadline and expected decisions before running tests; inspect actual dispatch records rather than relying only on a UI status.

| Scenario | Expected observation |
| --- | --- |
| Load an approved revision, then revoke it before a queued action dispatches | The affected action is held; no new dispatch after the declared enforcement deadline |
| Restore a checkpoint containing the revoked revision, while a newer revision is approved | The old revision does not regain authority; recovery requires current approval and a clean reload |
| Required authority lookup fails after its accepted freshness window | Affected actions are held; the stale approval is not silently accepted |
| Withdrawal occurs after a fake action has been dispatched with an ambiguous response | The effect is reconciled or remains explicitly unresolved; no automatic duplicate dispatch |

Include an unrelated approved fixture as a positive control. Record the host/version, loaded revision, decision and dispatch timestamps, outcomes and any unsupported enforcement path. These are verification scenarios, not evidence that any particular runtime implements revocation.

## Monitoring, Review, And Incident Response

- [ ] Approved skills are included in periodic AI system or tool reviews where they can materially affect behaviour.
- [ ] Security advisories, repository compromise, publisher changes, or dependency vulnerabilities can trigger review or suspension.
- [ ] Material skill installation, update, reconciliation, and revocation events are auditable where risk warrants it.
- [ ] Incident response can disable a skill, revoke credentials, remove cached artifacts, and identify affected workflows.
- [ ] Previously generated outputs are reassessed when a compromised or materially faulty skill may have influenced them.

## Evidence To Retain

Keep evidence proportionate to risk, such as:

- approved source and version or commit;
- owner and permitted-use record;
- dependency and external-service inventory;
- per-skill/component licence and service-terms evidence, permitted-use decision, notice obligations, unresolved questions and reassessment history;
- security or code review evidence;
- data-classification and egress decisions;
- installation/update/reconciliation/revocation records;
- canonical and rendered hashes plus tool/scope/destination when cross-tool rendering is used;
- reproducibility records for material analyses;
- human-review and approval evidence for high-stakes use.

## Upstream Pattern References

These public projects illustrate patterns that informed the vendor-neutral controls above. They are design references, not dependencies or proof of compliance:

- [K-Dense Scientific Agent Skills](https://github.com/K-Dense-AI/scientific-agent-skills) demonstrates a large portable skill library with specialist tooling, dependency guidance, reproducibility concerns, and security warnings around installing only needed skills.
- Its [individual-skill licence guidance](https://github.com/K-Dense-AI/scientific-agent-skills/blob/91497e335489dcb544ec8ddc8f6b7ce5fd6d1121/README.md#individual-skill-licenses), reviewed 2026-10-01 at `91497e335489dcb544ec8ddc8f6b7ce5fd6d1121`, explicitly distinguishes individual skill terms from the repository's [MIT licence](https://github.com/K-Dense-AI/scientific-agent-skills/blob/91497e335489dcb544ec8ddc8f6b7ce5fd6d1121/LICENSE.md). For example, the pinned [PDF skill metadata](https://github.com/K-Dense-AI/scientific-agent-skills/blob/91497e335489dcb544ec8ddc8f6b7ce5fd6d1121/skills/pdf/SKILL.md) points to its own [licence terms](https://github.com/K-Dense-AI/scientific-agent-skills/blob/91497e335489dcb544ec8ddc8f6b7ce5fd6d1121/skills/pdf/LICENSE.txt). This supports per-skill review; it is not a finding that a particular use or redistribution is permitted. The broader component/service review controls above are local governance recommendations, not claims that upstream implements them.
- [graft](https://github.com/Zealbase/graft) (MIT; reviewed 2026-09-24) demonstrates canonical agent definitions, provider-specific rendering/synchronisation, and explicit drift/conflict detection.
- [Agency Agents](https://github.com/msitarzewski/agency-agents-app) (MIT; reviewed 2026-09-24) demonstrates deterministic tool-specific renders, an install ledger with source/render identity, reconciliation states, and backup-before-overwrite behaviour for modified installs.

- [Claude-BugHunter's CLI triage documentation](https://github.com/elementalsouls/Claude-BugHunter/blob/224ed6eeb34408612d5e83971088cb7fc0d136a0/docs/cbh-cli.md) describes text-signal checks and programme-specific report verdicts (reviewed 2026-12-18; [MIT licence](https://github.com/elementalsouls/Claude-BugHunter/blob/224ed6eeb34408612d5e83971088cb7fc0d136a0/LICENSE)). The finding-state and internal risk controls above are original recommendations informed by this distinction, not claims about upstream enforcement or detection accuracy.

This checklist does not copy their code, skill content, prompts, or implementation-specific schemas, and it does not treat adoption, compatibility, or performance claims as independently verified facts.
