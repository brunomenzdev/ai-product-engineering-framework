# Framework implementation record

Maintainer record only. Product copies may remove it. The initial implementation is complete. Historical phase notes describe the state at the time of each phase. Use the review below for current priorities.

## Pre-release review · 2026-12-11

**Recommendation — hold the first official release** until the owner supplies the copyright holder, confirms a working private reporting route and checks onboarding from a clean template copy. Local baseline was commit `46792bd` with no local tags. Remote settings, release history and private reporting availability were not inspected.

### Findings

Critical means immediate serious harm, High warrants action before release, Medium affects repeatable adoption and Low affects clarity or maintenance. No Critical finding surfaced in this documentation review. This is not a security audit.

| Severity | Problem and impact at baseline | Change or recommendation | Affected files |
| --- | --- | --- | --- |
| High | The MIT notice still names a placeholder. Downstream copies would inherit unresolved attribution. | **Open.** Owner supplies the correct holder and verifies the year before tagging. | LICENSE, CONTRIBUTING.md |
| High | The private reporting route was conditional with no confirmed responder. A reporter could have no usable confidential channel. | **Open.** Clarified fallback. Maintainer must verify private reporting from a reporter account or publish a monitored alternative and confirm receipt of a harmless test. | SECURITY.md, CONTRIBUTING.md |
| High | Lean permitted consolidation while initialization called several full workflows, demanded a roadmap and implied a second request. A small task could trigger redundant discovery, documents and confirmation. | **Edited.** Use one record, request only decisions that change the plan and preserve risk-based gates. Test with a new user before release. | methodology/profiles.md, workflows/README.md, workflows/initialize-project.md, templates/project-context.template.md |
| Medium | Several context links looked mandatory for every task. Recursive reading could obscure the current decision. | **Edited.** Start from current records and one workflow. Consult linked material on demand. Measure actual context use during trials. | AGENTS.md, workflows/README.md |
| Medium | Planning offered three destinations without conditions. Implementation called UI review twice in its routing and implied a separate reviewer for solo work. Acceptance lacked a clear stopping point. | **Edited.** Route by missing decision, preserve current rendered evidence and stop at acceptance unless further work is authorized. | workflows/plan-mvp.md, workflows/implement-feature.md, workflows/review-feature.md |
| Medium | A copied template has no recorded baseline or migration contract. Wholesale updates could overwrite local instructions. | **Proposed.** Use the manual version and upgrade procedure below. | CHANGELOG.md, AGENTS.md, proposed framework-version.yml and workflows/upgrade-framework.md |
| Medium | Structural checks were one-off exercises. A later rename or malformed form could break onboarding silently. | **Proposed.** One offline validation job for upstream maintainers. | .github/ISSUE_TEMPLATE/, templates/, workflows/, proposed .github/workflows/validate.yml |
| Medium | Simulated handoffs establish neither productivity nor reliability. A feature roadmap alone cannot justify a stable release. | **Planned.** Compare matched tasks and gate releases on observed results. | examples/README.md, README.md, this record |
| Low | Readers had to infer how to reuse existing specifications. Methodological sources were scattered. | **Edited.** Added a reuse comparison, direct navigation and attribution. Preserve resource-specific uncertainty and terms. | README.md, skills/registry.md |
| Low | Setup advice, pending publication tasks and historical progress were mixed. Contribution guidance referred to a vague domain index. | **Edited.** Separate administrator setup, release ownership and historical notes. Keep changes Unreleased until tagged. | README.md, SECURITY.md, CONTRIBUTING.md, CHANGELOG.md, IMPLEMENTATION_PROGRESS.md |

### Upgrade proposal

At the first tag, consider a one-field root marker `framework-version.yml` containing `version: "0.1.0"`. This records the upstream baseline only. Keep the product version independent. Avoid adding an unverified source URL. Document the trusted upstream alongside the baseline in product context. Use patch releases for compatible corrections, minor releases for additions and clearly flagged pre-1.0 migrations. After 1.0 reserve breaking paths, required fields or approval changes for major releases. Each changelog entry should describe affected files, required migration and any action that can safely be skipped.

Trial this procedure in a downstream copy before adding a thirteenth workflow. Extract it to `workflows/upgrade-framework.md` only if repeated upgrades justify that navigation.

1. Identify the current baseline and target tag. If the marker is absent, establish provenance using the original snapshot or compare manually. Never guess from the product version.
2. Start from a clean review branch with a recoverable pre-upgrade commit. Compare old upstream, target and local files. Read intervening release notes. Inspect new instructions and actions before enabling them.
3. Apply relevant changes to methodology, templates and workflows. Merge local changes deliberately. Keep product code, docs, decisions, credentials and release history intact. Review AGENTS.md, licensing, repository policy and .github separately with their owners. Pause on conflicting authority.
4. Check internal links, local overrides and one real product task. Record intentional omissions and remaining migration work. Update the marker only after required migrations pass and the owner accepts the diff. Revert the isolated upgrade commit to restore both content and marker if necessary.

### Minimal validation proposal

Use one upstream-only GitHub Actions job on pull requests and pushes to the default branch. Limit permissions to contents read, disable persisted checkout credentials and pin checkout to a reviewed full commit SHA. Use a short timeout, no secrets and no privileged pull request trigger. Scope the job to the canonical repository once its identity is confirmed so product copies can replace framework files freely. See [GitHub’s secure use guidance](https://docs.github.com/en/actions/security-for-github-actions/security-guides/security-hardening-for-github-actions).

Use runner-provided Ruby with standard YAML support and one small repository check. No product installation, package manager, network link crawler or matrix is needed. Check the chosen runner for Ruby before enabling. Fail with file, line and reason.

- Verify root governance files, docs index, six domain folders, context template, initialization, workflow indexes, issue forms and PR template. Check indexed paths in both directions. Allow new entries without hard-coded totals.
- For the repository's inline Markdown syntax, resolve relative targets with exact Git path case, directory targets and simple heading fragments. Ignore code examples. Report unsupported anchors for manual review. Keep external availability and Mermaid rendering separate.
- Validate required template headings, placeholder syntax, workflow sections and next destinations. Check release-only placeholders outside templates. Treat an unresolved license holder as a release blocker.
- Parse YAML safely with aliases disabled. Check issue form names, descriptions, body entries and unique IDs. Syntax checks alone cannot confirm GitHub accepts a workflow or form.
- Exercise the job with a clean copy and isolated faults such as a renamed target, missing heading, malformed YAML and missing AGENTS.md. Expect a specific failure for each. No hosted job has been run.

### Paired evaluation protocol

Recruit consenting developers using a real small application or representative maintained test fixture. Before starting, freeze the base commit, synthetic fixtures, task text, allowed answers, acceptance tests, budget and scoring rules. Use the same model revision, settings, tools, repository conventions and human permissions in each pair. Keep existing coding rules and specifications in both conditions. Add only the framework and its entry instruction in the treatment. Use separate fresh worktrees and sessions with no shared transcripts. Disable optional skills in both.

| Scenario | Identical task in each arm | Independent acceptance checks |
| --- | --- | --- |
| Lean change | Add a local filter to an existing list of 20 synthetic jobs, 7 open. Keep the original ordering. No backend changes. | Open returns exactly 7, clearing restores 20, zero matches shows recovery, keyboard works and a narrow view remains usable. Inspect rendered output. Count documents and redundant questions. |
| Integration | Accept a partner shipment event. Simulate a response lost after commit, then retry the same event twice. | One durable business effect, stable receipt, conflicting payload rejected and a different tenant isolated. Restart before retry. Check storage independently of logs. |
| Handoff | In fresh sessions change one acceptance rule, preserving all other constraints. For the filter add an option for the 13 closed jobs. | Verify all three counts, prior accessibility behavior, preserved exclusions and whether the next contributor can identify the changed rule without prior chat. |

Run a pilot pair per task to debug the harness. Exclude pilots from the comparison. Then repeat at least three pairs per scenario with independently reset sessions, alternating which arm runs first. Assign different operators or counterbalance experience to reduce learning effects. Include setup, discovery, review, corrections and handoff time. Stop both arms at the same predeclared deadline. Retain failed and incomplete trials.

Primary measures are required checks passed over checks attempted **and** total required, critical failures and time to independently accepted change. Record elapsed and active human minutes separately. Compare paired time only for pairs completing both arms. Report timeouts separately. Track rework rounds, unnecessary approvals, new documents, unsupported claims and context tokens or cost where observable. Mark unavailable measurements unknown. A reviewer should run withheld checks on anonymized application diffs when feasible, then assess documentation and decision traceability separately.

Publish sanitized prompts, fixture revision, scoring rubric, run order, raw paired outcomes, median differences, ranges and limitations with permission. Treat any data isolation failure or fabricated validation as a blocker. Decide acceptable extra human effort before trials. Simplify or drop steps that consistently add effort without improving acceptance, recovery or handoff. Small samples inform revisions only. Seek independent replications before claiming general benefits. No comparative results are available.

## Historical implementation log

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
- Next — Initial build complete. See the pre-release review at the top for remaining owner actions.
