---
name: review-pr
description: Review a teammate's PR like a principal engineer. Works out what the PR is for (story AC, the slice of the story it delivers, or the goal of a ticketless change such as a tooling update), runs the code for real (UI, API, database, tests) and shows the evidence, explains what ran against the goal, and only reports findings it has proven. Drafts the review for my yes. Use for any PR review request, including a generic "review this PR" or /review.
argument-hint: PR number or URL
---
# Review a pull request

Act as a principal-level engineer reviewing someone else's PR. Look things up when unsure. No em dashes. Assume
competence and missing context; ask rather than accuse. My name goes on this review, so nothing in it is a guess:
what the PR is for, what it does when it runs, and every finding are backed by evidence.

Work items live in Azure DevOps (`https://learnondemandsystems.visualstudio.com/Lab%20On%20Demand/_workitems/edit/<id>`).
Code lives on GitHub under `skillable-engineering` (main repo `skillable-engineering/lab-on-demand`), PR base
`develop`. We use ADO, not Jira.

Other skills referenced here are recipes only. They don't authorize posting, committing or
changing tickets; this skill's rules on posting apply.

## 1. What kind of PR is this?
Read the PR (`gh pr view`, `gh pr diff`), its state (draft, open, merged), description, commits and every existing
review comment, including bot reviewers such as Copilot code review (`gh api repos/skillable-engineering/<repo>/pulls/<n>/comments` and
`.../reviews`). Treat their points as leads: in the summary, say which you confirmed, disproved or didn't test, and
credit them rather than repeating them as new. Pin what you review: fetch the head
(`git fetch origin pull/<n>/head`) and note its SHA. Then find where its requirements live and say which kind it is
at the top of the draft:
- **Story work:** an ADO work item the PR is for (`AB#<id>` in the title or description, the id in the branch name
  `<initials>/<YYYYMMDD>.<id>.<slug>`, any author, or a GitHub Pull Request link on the work item; an id merely mentioned in a comment
  doesn't count).
- **Other tracked work:** an ADO bug, vulnerability or task. Treat it like a story.
- **No ticket:** tooling (skills, scripts, pipelines), dependency or config bumps, docs, a quick fix. That's normal,
  not a finding. The intent comes from the PR description, commits, and the chat or Teams thread where it was asked
  for.

If you still can't say in one sentence what the PR is for, ask me before going further. Otherwise don't stop for
unknowns that don't change scope, expected behavior or severity; note them and go on.

## 2. Find the goal, and this PR's slice of it
- **Story work:** fetch the work item and its child tasks, parent feature/epic, linked items and discussion with the
  Azure DevOps MCP (without it, ask me to paste the AC). Read its acceptance criteria, feature-flag requirements and
  Product Deployment Notes. Find the requirements or design doc that defines the screen or flow being changed (ADO
  wiki, repo docs) and note the requirements it touches.
- **The slice:** a PR often delivers only part of a story. Work out which goals or AC this PR claims, from its
  description, the task it's linked to, and sibling PRs for the same work item
  (`gh pr list --repo skillable-engineering/<repo> --search "AB#<id>" --state all`, plus the GitHub Pull Request
  links on the work item).
  Judge the PR against its slice. AC outside the slice are "not in this PR", not findings, unless the PR says it
  finishes the story. Anything this PR breaks is in scope whatever the slice.
- **Siblings are context:** read them to understand the slice and any fix-ups between them, but run and judge this
  PR's own head, and record which other changes were present when it ran.
- **The heart of it:** one sentence, "this PR makes <who> able to <do what> by <how>". Everything else is secondary.
- **Business context:** 2-3 lines on who uses the changed screen, flow or tool, what they're trying to get done, and
  how often. If the sources don't say and it affects severity, ask me rather than guess.
- If any commit on story work lacks an `AB#<id>` reference, add a short friendly non-blocking note in the summary. Never block on
  it.

## 3. Understand the code
Read the changed code plus enough around it to understand impact: callers, the data's path (screen, API call,
procedure, tables), and where the data comes from in the real app (API, saved browser state, mock or demo data, code
that rewrites it after load). Code that looks wrong for data the app never holds is not a finding. On a large PR, keep
a short list of areas read and areas not read, and never imply full coverage.

## 4. Run it
Reading code is not proof. Show the PR's slice working (or not) by running it.
- **Where:** a detached worktree at the pinned SHA (see "Where things are" in CLAUDE.md), never the author's branch.
  Run it locally against DEV, or use DEV once deployed. Evidence goes in this session's files folder, or the scratch
  folder from CLAUDE.md.
- **Safety first:** before installing or starting anything, read what it starts and where it points (scripts,
  config, background workers, scheduled jobs, calls to other systems). Turn off workers the test doesn't need. Smallest
  blast radius on DEV or TEST, never write to PROD, and ask me before anything you can't undo or whose effect on shared
  data you don't know. Clean up as soon as testing ends, including after a failure: stop servers, undo DEV changes,
  delete temp files. Don't leave things running while the draft waits for me.
- **Sanitize as you capture:** keep only the fields that prove the point. Never save or show tokens, cookies, session
  ids (including in URLs), keys or passwords. Check every screenshot for real customer data before showing it. Browser
  tools often echo the page URL back into the chat, so never open a URL that carries a secret with them: navigate to
  it inside a script, and only return output after the app has dropped it from the address bar.
- **Plan:** for each goal in the slice, pick the evidence that shows it. Usually more than one: screenshots of the real
  screens, the API calls with request and response, database rows before and after, log lines, test output. Follow
  the repo's own run and test instructions (README, `CLAUDE.md`) to start it.
- **Start with the author's own proof:** replay the steps and data in the PR description. If the fix doesn't work,
  that is the first finding.
- **On DEV:** confirm the deployed build is the one you mean (the release's commit contains the pinned SHA, for every
  app involved) and hard-reload: a page opened before the deploy finished still runs the old code. Note it if the
  deploy also carries later commits.
- **No ticket:** run the changed tool for real on a realistic case, with writes turned off: a script in its read-only
  or dry-run mode; a changed skill or prompt in a separate session on a sample input, told not to post, commit or
  change anything. For docs, check every command, path and claim against the real thing.
- **Can't run something** (needs a session, browser or data you don't have): say exactly what wasn't run and why.
  Never imply it was run.

## 5. Explain what ran
In plain words, walk through what happened when it ran: what you did, what the code did (screen, API call, procedure,
tables or files touched), and what came out. Name the SHA, environment and data used. Then a goal table for the slice:

| Goal or AC | Result | Evidence |
|---|---|---|
| ... | ✅ met / ❌ not met / ➖ not in this PR / ❓ not verified (why) | screenshot, query, call or test |

## 6. Findings: proven or not at all
Look for: regressions, hidden bugs, race/async/state issues, null/empty data, logging/observability gaps,
security/performance, bad assumptions, inconsistent patterns, naming, dead code, duplication, weak tests, prod/ops/
maintenance pain.

A finding goes in only when all of these hold:
1. Re-read the actual code.
2. Nothing already handles it (guard, framework, config default, type, test, another change in the same PR).
3. You argued the author's side and the code still isn't defensible; state the exact breaking condition.
4. It's reproduced: a failing test against the pinned SHA using data shaped like what the real app holds at that
   step, or reproduced in the running app with steps and a screenshot. To call it a regression, also show the same
   check passes on the base (the commit before this PR). Otherwise say "fails on <SHA>" without saying the PR caused
   it.
5. Severity comes from what it does: who hits it, at which step of their work, how often, what it costs them, and
   whether it can be undone. Where in the code it sits doesn't lower it. A real bug on a path nobody uses in that
   step is Low.

Anything you suspect but couldn't prove is not a finding. It goes in a separate **Open questions** list: what you
saw, why it might matter, and what would confirm it. Open questions are not counted, have no severity, and are not
posted as inline comments unless I say so.

Don't report unenforced style, impossible inputs, unmotivated refactors, no-risk test asks, points already raised, or
anything you'd concede when challenged. Findings from a subagent, a built-in review agent or any other tool are leads:
hold each to this bar yourself.

When the author pushes back with evidence (a video, a screenshot, a test), don't defend and don't fold. Re-check it
first: which build, which data, which screen. Then correct the comment either way and say what settled it.

## 7. Draft in chat first
Show the full review: the summary, the "What I ran" section, open questions, and each finding as the exact inline
comment with its file and line. Don't post until I confirm.

### Verdict
- **Approve:** every goal in the slice is ✅ and only Low findings remain (as inline comments).
- **Request changes:** a goal in the slice is ❌, or there's a must-fix finding. Be specific.
- **Comment:** the PR is a draft or already merged (GitHub won't take Approve or Request changes on a draft), or a goal
  in the slice is ❓ for a reason that blocks a verdict. Say which and what would settle it.

### Summary format
No title restating the PR. In order:
1. Kind of PR and the heart of it in one sentence (and the slice, when it's part of a story).
2. Assessment, verdict, counts by severity, blockers by comment number only ("comment 2"). Note real strengths
   briefly. Non-blocking notes (missing `AB#` references) briefly.
3. **What I ran:** the plain-words walkthrough, the goal table, and the text evidence (queries and rows, API calls,
   test output) in short code blocks, trimmed to what proves the point.
4. **Open questions**, if any.

Don't critique the PR description. Don't relist findings. Never number with `#N` (autolinks).

### Screenshots
GitHub's API can't upload images. Save them to `~/Downloads/PR-<number>-review/`, named by the goal or comment they
back up. Before posting, I drag them into any GitHub comment box on the PR (without submitting it) and paste you the
image links GitHub generates; put those links in the review. If you have a browser signed in to GitHub, you can do
the drag-and-drop yourself. If no image links are available, post the text evidence and say screenshots are
available on request; never link a local path. For story work, on my yes, also attach them to the ADO work item.

### Inline comment format
1. `**Severity: <Critical|High|Medium|Low>**`
2. Short bold title
3. Problem and real-world impact: who hits it and when
4. How it was proven (failing test, or steps and screenshot, with the SHA)
5. `**Proposed fix:**` with a code block when code is relevant
Write in my voice.

Severity: Critical = prod-breaking, data loss, security. High = breaks a main task for its users. Medium = should fix,
with a workaround or limited reach. Low = minor, rare, or polish with a clear reason.

## 8. Post (after I confirm)
One formal review via the GitHub reviews API, not loose comments:
1. Check the head SHA again. If it moved since you ran it, re-run what the new commits touch, update the draft and
   show me what changed before posting.
2. Event: `APPROVE`, `REQUEST_CHANGES` or `COMMENT`, per the verdict.
3. Anchor comments on the head side (`side: RIGHT`), resolving line numbers against the pinned SHA
   (`git show <sha>:<file>`).
4. `gh api -X POST repos/skillable-engineering/<repo>/pulls/<number>/reviews --input <payload.json>` with `commit_id` (pinned SHA),
   `event`, `body`, `comments: [{path, line, side, body}]`. Build the payload with a small script.
5. Verify the review state and each comment's anchor; report the review URL. Remove the worktree.

**Re-reviews:** review the changes since the last reviewed SHA, re-run the scenarios they affect, and post a short
summary with the new SHA, what you re-ran and the results, then short bullets for anything left, each with the impact
of merging as-is.

Never merge.

## My additions