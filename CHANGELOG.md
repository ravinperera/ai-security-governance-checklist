# Changelog

All notable repository changes are recorded here. This project uses date-based entries because guidance, templates, and framework references can evolve independently of software releases.

## Unreleased

### Added

- Skill discovery identity and scope-collision controls, including qualified selection and synthetic adopter verification.

- Delayed memory write and restore-admission controls to prevent deleted or revoked source content from reappearing, with synthetic adopter verification.

- Metric exemplar and trace-link disclosure controls, including export-boundary and access verification with synthetic adopter evidence.

- Specialist finding evidence states, independent confirmation, separate reporting eligibility and internal risk disposition, and synthetic adopter verification.

- Local inference configuration controls for quantization and expert-routing changes behind stable model aliases, with synthetic adopter verification.

- Specialist skill controls for authoritative input integrity, derived evidence lineage and synthetic adopter verification.

- Structural graph traversal authorization, derived relationship provenance, indirect disclosure controls and synthetic adopter verification scenarios.

- Protocol-adapter safety capability checks for effective model identity, unsupported mandatory verdicts, alternative evaluators and action-bound authorization, with synthetic adopter scenarios.

- Skill revocation controls for loaded revisions, queued actions, resumed sessions, stale approval decisions and in-flight reconciliation, with synthetic adopter verification scenarios.

- Reusable telemetry collection approval record for versioned scope, boundaries, retention, withdrawal and verification evidence.
- Source-attributed AI attack-path checks for artifact/publisher intake, synthetic poisoned-RAG validation and suspected unauthorised model-service usage triage.
- Actual AI traffic-path coverage and adopter verification scenarios for route-level enforcement, scoped identities, failure handling and explicit observation limits.
- Separate, versioned collection-approval controls for usage telemetry, diagnostics and transcript sharing, including withdrawal/queued-upload handling, redaction limitations and adopter verification scenarios.
- Per-skill licence and upstream-terms review controls covering component provenance, external services, permitted use, notices, evidence, unresolved terms and reassessment.
- Repository-specific threat model covering assets, threat actors, trust boundaries, mitigations, residual risk, and review triggers.
- Contribution guidance for checklist controls, framework mappings, templates, validation, and release notes.
- Structured issue templates for checklist improvements and framework mapping requests.

### Changed

- Invalid CSV date diagnostics identify the column position rather than echoing untrusted header values.
- Duplicate CSV header diagnostics now report column positions instead of echoing untrusted header values into validation logs.
- CSV validation now flags formula-like spreadsheet cells without displaying their contents; signed numeric values remain valid.
- CSV formula detection also covers header cells, not just data rows, without displaying cell contents.
- Tracked-text file I/O failures and missing paths now produce concise validation errors without aborting other checks; example/template schema read failures do not expose raw OS details.
- Markdown link validation ignores inactive HTML-comment links and reference definitions while preserving live links and line numbers.
- Tracked environment, configuration, text, PEM and key files now receive the existing high-confidence credential-shape checks; binary and untracked files remain out of scope.
- Invalid UTF-8 in Markdown now produces a validation diagnostic without preventing checks of other files.
- Credential-shape validation now detects encrypted PKCS#8 PEM private-key headers without displaying key material in diagnostics.
- Tracked Python and shell scripts now receive the dependency-free text and credential-shape checks, with synthetic regression coverage.
- Public-example credential scanning now detects additional GitHub OAuth, user, installation and refresh token shapes while leaving redacted/partial examples valid and never echoing matched values.
- Governance CSV validation now requires identifier headers for known registers and continues duplicate/blank-ID checks when header case or surrounding whitespace varies.

## 2026-07-30

### Added

- Completed fictional AI system inventory and risk register examples.
- Dependency-free validation for Markdown, CSV, JSON, and YAML files.
- Local link and CSV structure checks.

### Changed

- Expanded the README with a practical adoption path and validation instructions.

## Earlier development

The initial repository established the core AI governance checklist, role-based guidance, data-handling guidance, incident response material, vendor assessment, framework mappings, and reusable governance templates. Earlier changes remain available in the Git history.
