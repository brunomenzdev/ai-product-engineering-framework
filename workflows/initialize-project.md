# Initialize project

**Purpose** — Turn an idea into a scoped plan without generating application code unless explicitly requested.

**When to use** — New template copy or onboarding an existing product.

**Required inputs** — Idea or current product, owner contact and known restrictions.

**Relevant context** — [profiles](../methodology/profiles.md) · [lifecycle](../methodology/lifecycle.md) · [project context](../templates/project-context.template.md) · [project records](../docs/README.md)

**Preconditions** — Inspect existing records and protect prior work.

## Execution steps

1. Summarize the idea, product type, primary user, task, problem and current workaround. Ask only for material gaps.
2. Inventory constraints, personal data, deployment, budget, deadlines and known evidence. Recommend a profile with rationale.
3. Create or update docs/project-context.md. Select only applicable [templates](../templates/README.md) and list unresolved decisions, risks and authority.
4. Run [discovery](discover-product.md) and [scope definition](define-product-scope.md). Record evidence, exclusions, acceptance and success criteria under docs/product. Obtain scope approval.
5. For human tasks [map journeys and define the experience](define-design.md). For major UI collect references and agree direction. For headless work skip visual artifacts.
6. [Define architecture](define-architecture.md) against drivers and record significant choices. Capture safety checks and release constraints.
7. [Plan the MVP](plan-mvp.md) as ordered, testable increments. Link outputs, blockers, next workflow and readiness in context. Stop before code.

## Decision points

For a new product, ask first about the person, the task and the cost of failure. Summarize the proposed boundary before asking about detailed preferences. For an existing product, compare approved documents with the working system and address only gaps relevant to the objective.

Use one concise record for related Lean decisions when possible. For Standard and Advanced, index evidence already available and schedule missing verification at the stage where it becomes possible. Do not create empty copies of every template.

When discovery changes the idea revisit affected scope. With missing approval keep downstream work provisional.

**Human approval** — Owner confirms scope, major direction and consequential technical decisions.

## Expected outputs

Project context, applicable domain records and actionable roadmap under docs.

**Validation criteria** — Trace the first increment to a user need, approved boundary, architecture and test. Check every unresolved blocker.

**Definition of completion** — The owner can see what is ready and what still blocks execution.

**Next recommended workflow** — Resume [discovery](discover-product.md) for unresolved needs or [MVP planning](plan-mvp.md) for sequencing gaps. Begin [feature implementation](implement-feature.md) only after a separate implementation request and readiness review. Follow the [resume rules](README.md) if interrupted.
