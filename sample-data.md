# Sample data — Proof-Before-Merge

> Exact fixtures to reproduce the demo on your own site (item 6 of the
> rebuild plan). Everything below is example data with example secrets
> only — no real credential appears anywhere. The same fixtures already
> exist on the project's own demo site (issue CLSD-6, decision page
> 3964940, PR #1); this file tells you how to recreate them, and how to
> delete them.

## What the sample data creates

| Piece | What it is | Used to show |
|---|---|---|
| Jira issue | Task "Add login rate limiting", Open, assigned | The work item the check reads |
| Confluence decision page | "Decision: login rate limiting", with one constraint | The decision that governs the change |
| Bitbucket pull request | `src/rateLimit.js`, 26 added lines, token bucket | The clean PR that returns GO |
| Bitbucket pull request (optional) | `src/config.js`, 1 added line with an AWS example key | The secret-in-diff PR that returns NO-GO |

## 1. Jira issue

Create a Task in any Jira project:

- **Summary:** `Add login rate limiting`
- **Description:** `Add a token-bucket rate limiter to the login endpoint.`
- **Assignee:** yourself (an unassigned issue fails the check — that is
  the check working, not a setup error).
- **Status:** Open / To Do.

Note the issue key (for example `CLSD-6` on the demo site, `PD-1` on the
second demo site). The decision page and the pull request must mention
this key.

## 2. Confluence decision page

Create a page in any Confluence space:

- **Title:** `Decision: login rate limiting`
- **Body** (paste exactly):

```text
Decision: use a token bucket for login rate limiting, with the timer
driven by Date.now(). Do not poll with setInterval.

Constraints:
MUST NOT CONTAIN: setInterval(
```

Rules the check applies to this page (so you can write your own):

- A constraint is one line — or one sentence inside a line — that
  **starts with** `MUST NOT CONTAIN: <literal>` or
  `MUST: <IDENT> = <number>`. The literal is matched exactly
  (case-sensitive) against added diff lines; it is not a regex.
- The constraint line must mention the issue key somewhere on the page,
  or the page must mention the key of a goal the issue is linked to —
  otherwise the check never finds the page.
- A decision page older than the configured max age (default 90 days)
  counts as STALE and fails the check. For the demo, create the page
  today so it is CURRENT.

## 3. Bitbucket pull request (the GO case)

In a Bitbucket repository:

1. Create a branch, for example `feature/<ISSUE-KEY>-rate-limit`.
2. Add one file, `src/rateLimit.js`, with a token-bucket limiter
   (about 26 lines — any correct token-bucket implementation works; the
   demo file uses `Date.now()` for its timer and contains no
   `setInterval(` call).
3. Open a pull request against `main` with the title
   `<ISSUE-KEY>: Add login rate limiting (token bucket)` and the issue
   key in the description.

Expected result: `merge-readiness` on the issue + this PR returns **GO**,
11/11 checks passing (the exact count is the current 11-check list).

## 4. Bitbucket pull request (the NO-GO secret case, optional)

Same repository, a second branch and pull request:

1. Add one file, `src/config.js`, with exactly one line:

```js
const AWS_ACCESS_KEY_ID = 'AKIAIOSFODNN7EXAMPLE';
```

`AKIAIOSFODNN7EXAMPLE` is the example key from the AWS documentation —
not a real key, safe to use in a demo. The check flags it by pattern
name (`AWS access key`) and never shows the value.

2. Open a pull request with the issue key in the title or description.

Expected result: **NO-GO** — check 8 fails with
`Secret content in diff: src/config.js:1 (AWS access key)`.

## 5. How to delete the sample data

- **Confluence decision page:** open the page → `…` (More actions) →
  **Archive and delete** → **Delete**, confirm "Send to trash?". The
  page is gone from search immediately.
- **Jira issue:** open the issue → `…` → **Delete** (or move it to a
  Done status if your project forbids deleting issues).
- **Bitbucket pull requests:** open the PR → **Decline**. Pull requests
  cannot be deleted, only declined or closed — that is a Bitbucket
  limit, not an app limit.
- **Bitbucket token:** revoke it in Bitbucket (**Personal settings →
  API tokens**) and/or uninstall the app — see "Deletion" in the README.

Note: if you created the stale-decision demo page ("Decision: login rate
limiting — v1 (superseded draft)"), it keeps appearing in every later
decision check for the same issue until you delete it. That is the check
working — delete the page when the demo is over.
