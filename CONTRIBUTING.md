# Contributing

Start with a concrete developer task and the decision the current material fails to support. For broad changes discuss the affected profiles and simpler alternatives in a feature request. Use [private reporting](SECURITY.md) for sensitive issues.

1. Create a focused branch from the current default branch. Read [agent guidance](AGENTS.md) and the relevant [methodology](methodology/README.md), [workflow](workflows/README.md) or [template](templates/README.md) index.
2. Put reusable guidance in methodology, field prompts in templates and execution order in workflows. Keep examples fictional and project records empty. Update indexes and [changelog](CHANGELOG.md) for user-visible changes.
3. Use English, lowercase kebab-case filenames, relative links and double-braced uppercase placeholders. Preserve the sections in neighboring templates and workflows. Verify external claims against publisher sources and state gaps.
4. Open changed Markdown, follow links from the file containing them and preview diagrams where supported. Walk the affected process using an [example](examples/README.md). Check Lean overhead, conditional UI steps and advanced risks. Record what you actually ran.
5. Inspect the diff for secrets, copied assets, broken references and unrelated edits. Submit a focused pull request with rationale, trade-offs, results and limitations.

Reviewers should reproduce the reported path, check the smallest profile still works without optional tools and verify that approval boundaries remain intact.

## Framework release

The release owner verifies the copyright notice in [LICENSE](LICENSE), confirms the private route in [SECURITY.md](SECURITY.md) with its responder and checks template creation in a clean copy. Check that initialization preserves product records and stops at the agreed boundary. Record limitations. At an authorized release, move shipped changes from Unreleased to a dated version in the [changelog](CHANGELOG.md), note migration impact and tag the reviewed commit. Keep a new Unreleased section for subsequent changes.
