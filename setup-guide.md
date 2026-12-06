# Setup guide — Proof-Before-Merge

> Lite guided onboarding (item 6 of the rebuild plan). Read this after
> installing the app. Every step below was run end-to-end on a fresh Jira
> Premium trial site on 05/12/2026; anything that did not work there is
> marked honestly instead of skipped.

## 1. What you need

- A Jira Cloud site **and** a Confluence Cloud site on the same Atlassian
  organization (both are required — the app reads issues from Jira and
  decisions from Confluence).
- A Bitbucket Cloud workspace with at least one repository and one open
  pull request (a public repository works without a token; a private one
  needs the token in step 4).
- Site-admin rights on the Jira/Confluence site (to install the app and to
  store the Bitbucket token).

## 2. Install (~2 minutes)

1. Open the installation link (in the README, or in the Devpost
   submission). It installs on Jira **and** Confluence in one flow.
2. On the consent screen, approve the 7 scopes and the one egress address
   (`https://api.bitbucket.org`). What each permission is for is listed in
   the README ("Permissions — what each one is for").
3. Confirm the app appears under **Apps → Manage apps** in Jira and in
   Confluence. No further configuration is needed to install.

## 3. Create sample data (~10 minutes)

Follow `sample-data.md`. In short: one Jira issue ("Add login rate
limiting"), one Confluence decision page that mentions the issue key and
writes one constraint (`MUST NOT CONTAIN: setInterval(`), and one
Bitbucket pull request that implements the work. The guide gives the exact
text to paste, and how to delete each piece afterwards.

You can skip this step if your site already has an issue, a decision page,
and a pull request to check.

## 4. Store the Bitbucket token (admin only, ~2 minutes)

The app reads pull requests through the Bitbucket REST API with a stored
API token. Forge cannot hold Bitbucket workspace scopes together with Jira
site scopes, so there is no OAuth path for Bitbucket — the token is the
only way in.

1. In Bitbucket, create an API token (**Personal settings → API tokens →
   Create API token**) with **read** access to the repositories you want
   to check. Give it a name you will recognise, e.g.
   `proof-before-merge-read`.
2. In Jira or Confluence, open Rovo Chat and say: `Set up the Bitbucket
   token`.
3. Rovo asks for your Atlassian account email and the token. Paste both.
   Rovo stores the token and never repeats it back.
4. Ask Rovo: `Is this PR ready to merge?` with the issue key and the PR
   URL. If the token works, the check reads the PR. If it does not, the
   tool says so plainly (see troubleshooting).

What happens to the token: it is stored in Forge app storage with
`kvs.setSecret` (encrypted at rest, readable only by this app's own
backend, never shown in any answer and never logged). The admin email is
stored separately as plain text — an email address is not a credential.
To replace the token, run step 2 again; the new value overwrites the old
one. To remove it entirely, revoke the token in Bitbucket (step 4.1 in
reverse) and/or uninstall the app — see "Deletion" in the README.

## 5. Run your first check

**In Jira (panel):** open the issue → **View app actions** →
**Proof-Before-Merge** → paste the Bitbucket pull request URL → **Check
merge readiness**. The panel shows the verdict first, then the checklist,
then the links.

**In Rovo Chat:** `Is PR https://bitbucket.org/<workspace>/<repo>/pull-requests/1 ready to merge for <ISSUE-KEY>?`

**Over MCP:** call `merge-readiness` with `issueKey` and `prUrl` (or
`workspace` + `repoSlug` + `prId`). The same three tools
(`get-issue-with-decisions`, `check-pr-diff`, `merge-readiness`) are
exposed to MCP-compatible clients.

## 6. Read the verdict

- **GO** — every check passed with cited evidence. Safe to merge.
- **NO-GO** — at least one check failed. The checklist names the failing
  check, the file and line, and the evidence link. Fix it and re-check;
  do not merge.
- **NEEDS-MORE-EVIDENCE** — no check failed, but at least one could not
  be verified (UNKNOWN). The checklist names what is missing. Gather the
  missing evidence first; do not merge on a guess.

The verdict is deterministic: it comes only from the tool, never from the
model. Rovo reports the tool's verdict exactly as returned. A change with
no Confluence decision governing it is NEEDS-MORE-EVIDENCE ("No decision
governs this change"), never NO-GO — and a decision that governs the whole
linked goal also counts, so a change governed through its goal does not
raise the alert.

## 7. Troubleshooting

| Symptom | What it means | What to do |
|---|---|---|
| `[UNKNOWN] PR readable — No Bitbucket API token is configured yet` | No token stored for this installation. | Do step 4. Until then every PR check is UNKNOWN, never a guessed verdict. |
| `[UNKNOWN] Decision coverage — No decision governs this change` | No Confluence decision mentions the issue key (directly or through a linked goal). | Link a decision page to the issue, or confirm none is needed. This is informational, never a NO-GO. |
| `[UNKNOWN] … Teamwork Graph unavailable …` | The graph could not be reached. | The verdict still stands on the other checks; the graph is extra context only, never part of the verdict. Retry later. |
| Rovo does not appear on a brand-new trial site | Known Atlassian rollout gap: Rovo is not yet added to every new site even when the conditions are met. | The Jira panel and the MCP tools work without Rovo — use those. Rovo on the site appears once Atlassian adds it. |
| `merge-readiness` returns an error naming a missing issue key or PR link | The tool was called without the identifiers it needs. | Give the issue key and the PR URL (or workspace + repo + PR id). The tool never guesses which issue or PR you mean. |

## 8. Deletion

See "Deletion" in the README: replace or revoke the token, uninstall the
app, and delete the sample data. Uninstalling stops the app from reading
anything immediately; the stored token is soft-deleted by Atlassian and
destroyed at the end of their retention period.
