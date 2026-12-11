# AI Product Engineering

A Markdown framework for taking a product idea through discovery, design, architecture, implementation and release with an AI coding agent.

[Quick start](#quick-start) · [Workflows](workflows/README.md) · [Templates](templates/README.md) · [Examples](examples/README.md) · [Agent instructions](AGENTS.md)

## Why this exists

A request like “build a dashboard for my repair shop” leaves important questions open. Which decision should the screen support? Who can see which jobs? What happens when a save times out? An agent can produce working code before anyone answers those questions.

This repository helps solo developers, technical founders, software engineers and small teams make those choices explicit. Humans own product direction and consequential commitments. Agents can organize evidence, propose alternatives, implement small changes and report what they actually verified. The framework complements engineering judgment.

Use it for mobile and web apps, SaaS, internal tools, backend APIs, distributed systems, CLIs and AI-powered products. Select only the records and checks that matter to the product. The core requires no framework runtime, agent subscription or external skill.

## Quick start

1. On a GitHub repository with the template setting enabled, select **Use this template → Create a new repository**. Choose the owner, name and visibility. The default branch is sufficient. Select **Create repository from template**. See [GitHub’s creation guide](https://docs.github.com/en/repositories/creating-and-managing-repositories/creating-a-repository-from-a-template).
2. Open the new working copy in your editor or coding agent. For a manual walkthrough, open [initialization](workflows/initialize-project.md).
3. Give the agent one of the prompts below. Replace the bracketed text with what you know. Unknowns can stay open.
4. Review the resulting project context, proposed scope and unresolved decisions under [docs](docs/README.md). Approve a bounded first increment before asking for code.

### New product

```text
Read AGENTS.md and follow workflows/initialize-project.md.
My idea is [idea] for [audience]. Today they [current workaround].
Known constraints are [platform, time, data or budget limits].
Start Lean unless the risks justify more depth. Ask about material gaps,
record assumptions and propose an MVP with acceptance checks.
Write the relevant records under docs/. Stop before application code.
```

### Existing product

```text
Read AGENTS.md, inspect existing records and the affected code.
Our next objective is [outcome]. Identify the lifecycle stage and the
smallest relevant workflow. Preserve approved decisions, flag conflicts
and propose the next verifiable slice. Do not implement it yet.
```

### First approved feature

```text
Read AGENTS.md and the approved scope linked from docs/project-context.md.
Follow workflows/implement-feature.md for [slice ID]. Show the planned
changes and checks. Stay within scope, run the relevant checks and use
workflows/review-feature.md. Report evidence and anything still unverified.
```

## How delivery works

The [principles](methodology/principles.md) favor evidence, reversible choices, intentional interaction design and early validation. Enter the [lifecycle](methodology/lifecycle.md) at the first unmet prerequisite. Revisit affected decisions when evidence changes.

```mermaid
flowchart TD
    A[Initialize] --> B[Discover the problem]
    B --> C[Agree on scope]
    C --> D{Human interface?}
    D -->|Yes| E[Define the experience]
    D -->|No| F[Choose architecture]
    E --> F
    F --> G[Plan a slice]
    G --> H[Implement and validate]
    H -->|Defect| H
    H -->|Ready and authorized| I[Release and observe]
    I -->|New evidence| B
    I -->|Next slice| G
```

| Discipline | How it affects the next change |
| --- | --- |
| [Product](methodology/product/discovery.md) | Separate user observations from hypotheses, challenge proposed features and define measurable acceptance and exclusions. |
| [Design](methodology/design/design-engineering.md) | Map tasks, study references, extract visual DNA, agree on art direction, define shared rules, build components and inspect rendered states. |
| [Architecture](methodology/architecture/architecture-principles.md) | Compare the simplest viable approach against quality constraints. Preserve significant trade-offs and reversal triggers in ADRs. |
| [Engineering](methodology/engineering/development-practices.md) | Deliver a small vertical change with explicit contracts, migration paths and review evidence. |
| [Quality](methodology/quality/risk-based-testing.md) | Match checks to likely harm. Distinguish failed, unavailable and executed checks. |
| [Delivery](methodology/delivery/release-management.md) | Confirm authority, monitor the release, rehearse recovery and feed observations into planning. |

### Choose a profile

| Profile | Start here when | Typical record |
| --- | --- | --- |
| **Lean** (default) | Exploring an idea or a small reversible MVP | A short context, scope, solution outline and checks can share one document. |
| **Standard** | Operating an ongoing production application | Add requirements, drivers, security assessment, test strategy and release evidence. |
| **Advanced** | Handling substantial harm, distributed recovery or regulatory constraints | Link decisions to controls, reviewers, verification and recovery evidence. |

The [profile guide](methodology/profiles.md) defines conditional requirements and how to change depth. A small interface change still needs visual review. A headless system can skip visual artifacts.

### Worked path from idea to evidence

Consider the fictional [repair shop platform](examples/web-saas/README.md). The following describes a possible development cycle.

1. **Discover** how clerks recover from interrupted saves. Suppose the owner approves requirement W1, recording one job even when a save is retried. Billing stays outside the MVP.
2. **Design** a short intake form that keeps the draft visible after a timeout, announces success and returns focus to the job list.
3. **Decide** to use a shop-scoped submission key and one transaction. Record the trade-off before committing to it.
4. **Plan** the permission check, persistence rule and form as one slice. Specify a lost-response test and an independent tenant isolation check.
5. **Validate** by interrupting the response after commit and retrying. Require one stored job, one visible confirmation, no cross-shop access and an inspected narrow layout. Attach actual results before closing W1.

The example contains no executable application. These are expected checks, with no claimed test results.

## Repository map

| Location | Responsibility |
| --- | --- |
| [AGENTS.md](AGENTS.md) | Starting instructions and decision boundaries |
| [methodology/](methodology/README.md) | Reusable engineering guidance and profiles |
| [workflows/](workflows/README.md) | Twelve resumable processes from discovery through release |
| [templates/](templates/README.md) | Project context and 46 domain templates |
| [docs/](docs/README.md) | Product-specific records populated in your copy |
| [examples/](examples/README.md) | Fictional outputs for [mobile](examples/mobile-app/README.md), [web SaaS](examples/web-saas/README.md) and [backend API](examples/backend-api/README.md) |
| [skills/](skills/README.md) | Optional resources and supply-chain review |
| [.github/](.github/) | Issue forms and pull request guidance |

## Working with agents

The instructions use ordinary Markdown. For Codex, Claude Code, Cursor, Gemini CLI or another assistant, explicitly supply [AGENTS.md](AGENTS.md) if the tool does not load it. No cross-agent compatibility suite has been run. File access, command execution, browser control and screenshot inspection depend on the host. A text-only assistant can guide discovery and prepare checks for a human to execute.

[Agent governance](methodology/ai-collaboration.md) reserves strategic decisions and destructive actions for authorized humans. Routine reversible work can proceed within scope. Keep untrusted content separate from instructions and private data out of prompts. [Optional resources](skills/registry.md) require separate review. No skill is installed by the template.

## Maintaining the template

Before public release, complete the copyright attribution, choose a private security reporting channel and inspect the [changelog](CHANGELOG.md). After authorized publication, a repository administrator can open **Settings**, enable **Template repository** and confirm that **Use this template** appears. See [GitHub’s template setup guide](https://docs.github.com/en/repositories/creating-and-managing-repositories/creating-a-template-repository).

In a product copy, replace this introduction with product setup instructions, review inherited governance files and preserve applicable license notices. Archive the framework progress record if unnecessary.

### Roadmap

- Trial the initialization prompts with different agents and document observed capability gaps.
- Evaluate a lightweight optional link and template checker based on contributor needs.
- Extend examples with an existing-system migration and a CLI journey.

Propose changes through [contributing guidance](CONTRIBUTING.md). Report sensitive issues using [security guidance](SECURITY.md).

## License

[MIT](LICENSE). External resources retain their own terms.
