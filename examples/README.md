# Illustrative projects

These fictional walkthroughs illustrate compact outputs. They contain no research results, tested products or actual approvals. Start from the idea in each, follow [initialization](../workflows/initialize-project.md), then compare decisions and gaps.

- [Mobile](mobile-app/README.md) — Lean with local privacy constraints and original sketches.
- [Web SaaS](web-saas/README.md) — Standard with tenant isolation and incremental delivery.
- [Backend API](backend-api/README.md) — Advanced with reliability and recovery evidence requirements.

## Initialization dry runs

These are simulated handoffs. Each starts from the idea in the linked example, drafts context and chooses records, then checks which decision would block implementation. No application code, external skills or paid service is needed.

| Case | Selected path and records | First acceptance check | Resume point |
| --- | --- | --- | --- |
| Mobile · Lean | Discovery → scope → original sketches and direction → local storage decision → one activity. Combine scope, success and checks in context. | M1, reopen offline after interruption and find one completion. | Confirm adult-only operation, platform and loss of device data. Visual verification awaits a build. |
| SaaS · Standard | Discovery → role matrix → intake flow and system → shared store → access controls before intake. Add security, testing and release records. | W3, deny another shop access. Then retry W1 without creating a duplicate. | Confirm roles, provider and retention before committing to identity design. |
| API · Advanced | Discovery → acceptance semantics → inbox ADR → contract and recovery plan. Skip visual records. Trace receipt IDs to integration and reconciliation checks. | Repeat submission after a lost acknowledgment and observe one durable effect. | Agree on throughput, deduplication window and recovery objectives before sizing. |

To test resumption, change only the API recovery objective. Reopen driver prioritization, capacity, ADR assumptions and recovery checks. Retain accepted message fields unless the new objective affects the contract.
