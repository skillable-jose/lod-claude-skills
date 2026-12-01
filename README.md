# lod-claude-skills

Claude Code skills for clean-architecture .NET/TypeScript solutions (built against the `lab-on-demand` conventions).

## Skills

- **install-clean-arch-rules** — deploys the bundled coding/testing rules to `<repo-root>/rules/`. Run this first.
- **bootstrap-clean-arch** — scaffolds clean-architecture modules and generates per-module `CLAUDE.md` files from the deployed rules.
- **write-unit-tests** — plans and writes xUnit + Moq(Strict) unit tests for a class, following the one-method-deep / virtual-mock testing convention.
- **commit** — stages and commits with team conventions: 50/72 rule, `AB#<id> - <summary>` subject, `refs: AB#<id>` footer, `<initials>/<YYYYMMDD>.<id>.<slug>` branches, secret scan.
- **self-review-for-pr** — critically reviews your own change against the ADO work item before opening a PR to `develop`, and fixes its own findings.
- **review-pr** — reviews a teammate's PR by running the change, checking it against the ADO work item, and drafting only proven findings for approval before posting.
