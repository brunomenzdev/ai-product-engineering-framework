# Framework implementation record

This tracks the template itself. Downstream projects may archive or remove this file. Resume by checking the latest entry, the working tree and AGENTS.md. The approved sequence is foundation, product, design, architecture and engineering, quality and delivery, skills and examples, publication materials, then validation.

## Phase 0 — Planning

Inspected empty main branch, no commits. No files created or modified. Owner approved the phased plan, Lean default, 47 templates and 12 workflows. Next phase was foundation. Remote operations excluded.

## Phase 1 — Foundation

- Created — `README.md`, `AGENTS.md`, `methodology/README.md`, `methodology/principles.md`, `methodology/lifecycle.md`, `methodology/profiles.md`, `methodology/ai-collaboration.md`, `methodology/documentation-governance.md`, `docs/README.md`, `docs/product/.gitkeep`, `docs/design/.gitkeep`, `docs/architecture/.gitkeep`, `docs/engineering/.gitkeep`, `docs/quality/.gitkeep`, `docs/delivery/.gitkeep`, `docs/architecture/decisions/.gitkeep`, `templates/README.md`, `templates/project-context.template.md`, `workflows/README.md`, `workflows/initialize-project.md`, `IMPLEMENTATION_PROGRESS.md`
- Modified — None
- Decision — Lean default, selective context and resumable handoffs.
- Validation — Inspected empty Git tree and compared foundation guidance with approval boundaries.
- Outstanding — Domain routing depends on later phases.
- Next — Product engineering.

## Phase 2 — Product

- Created — `methodology/product/discovery.md`, `methodology/product/product-vision.md`, `methodology/product/requirements.md`, `methodology/product/mvp-and-prioritization.md`, `methodology/product/metrics-and-validation.md`, `templates/product/product-vision.template.md`, `templates/product/product-discovery.template.md`, `templates/product/product-requirements.template.md`, `templates/product/user-personas.template.md`, `templates/product/user-journeys.template.md`, `templates/product/mvp-scope.template.md`, `templates/product/product-roadmap.template.md`, `templates/product/success-metrics.template.md`, `workflows/discover-product.md`, `workflows/define-product-scope.md`, `workflows/plan-mvp.md`
- Modified — `IMPLEMENTATION_PROGRESS.md`
- Decision — Use evidence labels and a removal test for MVP scope.
- Validation — Foundation check found the planned discovery link pending. Walked an undefined audience through discovery to an experiment, leaving validation unknown.
- Outstanding — Wire design and implementation routes when available.
- Next — Design engineering.

## Phase 3 — Design

- Created — `methodology/design/design-engineering.md`, `methodology/design/ux-discovery.md`, `methodology/design/visual-discovery.md`, `methodology/design/visual-dna-and-art-direction.md`, `methodology/design/design-systems.md`, `methodology/design/component-selection.md`, `methodology/design/interaction-design.md`, `methodology/design/accessibility.md`, `methodology/design/ai-design-anti-patterns.md`, `methodology/design/visual-quality-assurance.md`, `templates/design/design-principles.template.md`, `templates/design/visual-references.template.md`, `templates/design/visual-dna.template.md`, `templates/design/art-direction.template.md`, `templates/design/design-system.template.md`, `templates/design/design-tokens.template.md`, `templates/design/component-inventory.template.md`, `templates/design/ux-flow.template.md`, `templates/design/accessibility-requirements.template.md`, `templates/design/design-review.template.md`, `workflows/define-design.md`, `workflows/polish-ui.md`
- Modified — `IMPLEMENTATION_PROGRESS.md`
- Decision — Use six stages and require actual inspection for visual completion.
- Validation — Phase 2 link and contract checks passed across 30 Markdown files. Matched design guidance to six stages and 18 contextual signals.
- Outstanding — Feature review routing follows in phase 5.
- Next — Architecture and engineering.

## Phase 4 — Architecture and engineering

- Created — `methodology/architecture/architecture-principles.md`, `methodology/architecture/architectural-drivers.md`, `methodology/architecture/technology-selection.md`, `methodology/architecture/system-design.md`, `methodology/architecture/data-and-integrations.md`, `methodology/architecture/security-architecture.md`, `methodology/architecture/deployment-and-reliability.md`, `methodology/architecture/decision-records.md`, `templates/architecture/architecture-vision.template.md`, `templates/architecture/architecture-drivers.template.md`, `templates/architecture/technology-selection.template.md`, `templates/architecture/system-context.template.md`, `templates/architecture/solution-architecture.template.md`, `templates/architecture/data-architecture.template.md`, `templates/architecture/integration-architecture.template.md`, `templates/architecture/security-architecture.template.md`, `templates/architecture/deployment-architecture.template.md`, `templates/architecture/adr.template.md`, `methodology/engineering/development-practices.md`, `methodology/engineering/dependencies-and-configuration.md`, `methodology/engineering/contracts-and-migrations.md`, `methodology/engineering/error-handling-and-observability.md`, `methodology/engineering/version-control-and-review.md`, `methodology/engineering/continuous-integration-and-delivery.md`, `methodology/engineering/refactoring-and-technical-debt.md`, `templates/engineering/engineering-standards.template.md`, `templates/engineering/development-environment.template.md`, `templates/engineering/feature-specification.template.md`, `templates/engineering/implementation-plan.template.md`, `templates/engineering/api-contract.template.md`, `templates/engineering/technical-debt.template.md`, `workflows/define-architecture.md`, `workflows/implement-feature.md`, `workflows/refactor-code.md`, `workflows/resolve-technical-debt.md`
- Modified — `IMPLEMENTATION_PROGRESS.md`
- Decision — Keep architecture and engineering separate. Require evidence for added complexity.
- Validation — Phase 3 checks passed across 52 Markdown files. Compared a single module with independently operated services and traced lost acknowledgments through the data guide.
- Outstanding — Connect implementation to quality gates.
- Next — Quality and delivery.

## Phase 5 — Quality and delivery

- Created — `methodology/quality/risk-based-testing.md`, `methodology/quality/testing-strategies.md`, `methodology/quality/security-and-privacy.md`, `methodology/quality/definitions-of-ready-and-done.md`, `methodology/quality/release-readiness.md`, `templates/quality/testing-strategy.template.md`, `templates/quality/test-plan.template.md`, `templates/quality/definition-of-ready.template.md`, `templates/quality/definition-of-done.template.md`, `templates/quality/ui-definition-of-done.template.md`, `templates/quality/security-review.template.md`, `templates/quality/release-readiness.template.md`, `methodology/delivery/release-management.md`, `methodology/delivery/deployment-and-rollback.md`, `methodology/delivery/operational-readiness.md`, `methodology/delivery/incident-management.md`, `methodology/delivery/continuous-improvement.md`, `templates/delivery/release-plan.template.md`, `templates/delivery/deployment-strategy.template.md`, `templates/delivery/operational-readiness.template.md`, `templates/delivery/incident-report.template.md`, `templates/delivery/post-release-review.template.md`, `workflows/review-feature.md`, `workflows/release-product.md`
- Modified — `workflows/initialize-project.md`, `workflows/define-product-scope.md`, `workflows/define-design.md`, `workflows/plan-mvp.md`, `workflows/implement-feature.md`, `workflows/polish-ui.md`, `workflows/refactor-code.md`, `IMPLEMENTATION_PROGRESS.md`
- Decision — Use common gates with feature, technical and UI additions. Separate completion from release authority.
- Validation — Phase 4 checks passed across 87 Markdown files. Walked missing rendered evidence and unknown recovery through hold conditions.
- Outstanding — Run full inventory and example simulations.
- Next — Skills and examples.

## Phase 6 — Skills and examples

- Created — `skills/README.md`, `skills/registry.md`, `examples/README.md`, `examples/mobile-app/README.md`, `examples/web-saas/README.md`, `examples/backend-api/README.md`
- Modified — `IMPLEMENTATION_PROGRESS.md`
- Decision — Use publisher-linked entries, explicit uncertainty and three compact fictional cases.
- Validation — Phase 5 checks passed for 111 Markdown files, 47 templates and 12 workflows. Inspected publisher pages without executing integrations.
- Outstanding — Some candidate identities, rights and agent support remain unverified.
- Next — Publication materials.

## Phase 7 — Publication materials

- Created — `LICENSE`, `CONTRIBUTING.md`, `SECURITY.md`, `CHANGELOG.md`, `.github/ISSUE_TEMPLATE/bug-report.yml`, `.github/ISSUE_TEMPLATE/feature-request.yml`, `.github/pull_request_template.md`
- Modified — `README.md`, `methodology/README.md`, `templates/README.md`, `workflows/README.md`, `IMPLEMENTATION_PROGRESS.md`
- Decision — Use publisher-linked GitHub setup guidance and explicit attribution placeholder.
- Validation — Phase 6 link checks passed across 117 Markdown files. Checked both GitHub setup paths against GitHub Docs.
- Outstanding — Copyright holder and private reporting channel need owner input before publication. No publication requested.
- Next — Final validation.

## Phase 8 — Final validation

- Created — None
- Modified — `workflows/initialize-project.md`, `workflows/plan-mvp.md`, `workflows/implement-feature.md`, `templates/quality/ui-definition-of-done.template.md`, `templates/project-context.template.md`, `templates/README.md`, `examples/README.md`, `IMPLEMENTATION_PROGRESS.md`
- Decision — Linked initialization directly to its component workflows, clarified conditional review and added a first-slice field. Preserve fictional records outside docs.
- Validation — Checked requested filenames, paths, link targets and anchors, directory indexes, template and workflow sections, YAML and example JSON. Parsed Mermaid grammar with VS Code’s installed parser using counters for DOM callbacks (9 nodes, 12 connections). Simulated all three initialization routes in memory and reviewed evidence, approval and resumption boundaries.
- Outstanding — No GitHub rendering, application tests, agent interoperability or third-party installations tested. Unverified sources remain labeled. Owner attribution and a private contact remain publication tasks.
- Next — Framework work complete. Keep local until publication is authorized.
