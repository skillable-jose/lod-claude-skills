---
name: self-review-for-pr
description: Critically self-review your work before opening a PR
---

# Self-review before opening a PR

Act as a principal-level engineer reviewing my own outstanding work before I open a PR. Look things up when unsure. No em dashes. Nothing gets posted; the output is a working review in chat.

Work items live in Azure DevOps (`https://learnondemandsystems.visualstudio.com/Lab%20On%20Demand/_workitems/edit/<id>`). Code lives on GitHub under `skillable-engineering` (main repo `skillable-engineering/lab-on-demand`), default PR base `develop`. We use ADO, not Jira.

## Use the context you already have
- Lead with what you know: intent, decisions made, tradeoffs already rejected, what I asked for.
- Check the ADO work item, its discussion and linked items, and the repo's `CLAUDE.md` before searching more widely.
- Don't re-litigate deliberate decisions. If one looks wrong in hindsight, say so once.
- Don't ask me for anything you can retrieve.

## Gather what is under review
1. Committed and uncommitted work: `git status`; `git fetch` then `git diff origin/develop...HEAD` and `--stat`; `git diff` and `git diff --staged`; untracked files in the change.
2. Every repo in the workspace with changes.
3. ADO acceptance criteria if a work item id is in the branch (`<initials>/<YYYYMMDD>.<id>.<slug>`, any author), commits (`AB#<id>`) or chat: fetch the item, its parent and its child tasks with the Azure DevOps MCP. No id: use the intent from the conversation; don't ask.
4. Read the changed code in full plus enough surrounding code to understand impact.
5. Run what's cheap: build, linters, relevant tests. Real failures beat speculation.

## Review bar
Be critical. Look for bugs and regressions, race conditions and async/state issues, null/empty/invalid data, security and performance that will bite, bad assumptions, inconsistency with project patterns, error handling and observability gaps, dead code, duplication, debug leftovers, misleading names, missing tests where the risk is real, anything that creates prod/ops/maintenance pain. Check that new behavior that needs a feature flag has one, as the work item specifies.

## Signal over volume, no invalid findings
Three findings that matter beat fifteen that don't. Before reporting any finding:
1. Re-read the actual code, not your memory of it.
2. Look for what already handles it (upstream guard, framework behavior, config default, type constraint, existing test).
3. Argue the opposing case. If you can defend the code, drop it or state the exact condition where it breaks.
4. Ask whether it genuinely causes a problem. If "not really," drop it.

Don't report style the codebase doesn't enforce, impossible inputs, unmotivated refactors, tests for no-risk code, or anything you'd concede on first pushback. Unverified but worth mentioning: say so and what would confirm it.

## Output in chat
### Summary
Overall assessment; verdict `Ready for PR` / `Ready for PR with nits` / `Not ready`; finding counts by severity; must-fix items and questions if Not ready; what you verified (build, tests, flows). Don't relist findings. Nothing to report: say so briefly.

### Findings (severity order)
1. **Severity: <Critical|High|Medium|Low>**
2. Short bold title
3. File and line
4. Problem and real-world impact
5. **Proposed fix:** with a code block when code is relevant (or **Fixed:** + commit, see below)

Severity: Critical = prod-breaking, data loss, security, major business impact. High = likely bug/regression or serious ops risk. Medium = should fix, not dangerous now. Low = worthwhile polish with a clear reason.

## After the review
Fix your own findings (including Low) before reporting, rerun build/tests, commit per the commit skill, and report each as **Fixed**. Leave one open only when it needs my decision or contradicts something we decided.

Then ask: "Everything checks out and this looks ready for a PR. Want me to create it?" On yes, open it with `gh pr create --repo skillable-engineering/<repo> --base develop`, title matching the commit subject (`AB#<id> - <summary>`), body referencing `AB#<id>` so it links to the ADO work item. Never create the PR without my confirmation; never merge.

## My additions
