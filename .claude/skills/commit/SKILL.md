---
name: commit
description: Stage and commit work following Skillable team conventions and the 50/72 Rule (AB# work item subjects, refs footer, team branch names)
---

# Create a commit

Commit outstanding changes following these conventions. Works with multi-repo setups: figure out which repo the changes belong to and scope every git command to it (`git -C <repo>`). If more than one repo has relevant changes, handle each separately and say which repos you touched.

Work items live in Azure DevOps (`https://learnondemandsystems.visualstudio.com/Lab%20On%20Demand/_workitems/edit/<id>`). Code lives on GitHub under `skillable-engineering` (main repo `skillable-engineering/lab-on-demand`). We use ADO, not Jira.

## Pre-commit checks

1. The commit author must be my Skillable work email (`@skillable.com`). If `git config user.email` differs, set it for this repo. Never a personal email.
2. Review `git status` and `git diff` before writing the message so it reflects the work.
3. Never commit to `develop`, `main` or `master`. If you're already on a feature branch, keep it whatever its name. If you need a new one, name it `<initials>/<YYYYMMDD>.<work item id>.<short-slug>` using the committer's initials, e.g. `jm/20261201.103883.password-policy`, and move the work onto it.
4. Find the ADO work item id from the branch name (any `<initials>/<date>.<id>.<slug>` branch, or a work item id anywhere in it), earlier commits or the conversation. If there is none, ask once; don't invent one.
5. Stage explicit files (never `-a`/`-A` blindly); leave out unrelated and in-progress files.
6. Say whether a README update is needed (updated vs not needed).

## Commit message format

- **50/72 Rule:** subject at most 50 characters, counting the `AB#<id> - ` prefix (count it before committing); body lines wrapped at 72.
- **Subject:** `AB#<work item id> - <imperative summary>`, e.g. `AB#103883 - Harden the Pwned Passwords client` (45 chars). Capitalized, no trailing period.
- Blank line, then a short body: a sentence of context and/or `- ` bullets.
- Explain what changed and why, not file-by-file details.
- End the body with `refs: AB#<work item id>`, e.g. `refs: AB#103883`. The `AB#` syntax links the commit to the ADO work item.
- No AI attribution, co-author lines, or tool signatures.
- Pass the message with `-F <file>` or multiple `-m` flags.

Example:

```
AB#103883 - Harden the Pwned Passwords client

Requests could hang the login flow when the API was slow.
- Add a 5s timeout and fail open with a warning log
- Cover the timeout path with a unit test

refs: AB#103883
```

**Security check:** scan the staged diff for secrets, credentials, connection strings, or local-only config; stop and say so if you find any.

## After committing

- Report the hash and subject.
- Don't push or open a PR. (PRs go to GitHub via `gh`, base `develop`, title matching the commit subject, body referencing `AB#<id>`.)
- Never bypass hooks (`--no-verify`); never amend pushed commits.
- If the changes cover unrelated concerns, suggest splitting them.

Reference: https://www.conventionalcommits.org/en/v1.0.0/

## My additions
