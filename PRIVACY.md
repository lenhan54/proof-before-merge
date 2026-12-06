# Privacy Policy — Proof-Before-Merge

Last updated: 6 December 2026.

Proof-Before-Merge is a Forge app for Atlassian Cloud (a Rovo agent, MCP
tools, and a Jira issue panel) built for the Codegeist 2026 hackathon. It
checks whether a Bitbucket pull request is ready to merge, against its
Jira issue and the team's Confluence decisions.

## What the app accesses

When you ask it a merge-readiness question, the app reads:

- the Jira issue you name (summary, status, priority, assignee);
- Confluence pages that mention that issue key (decision pages);
- the Bitbucket pull request you name (title, branch, file list, and diff).

It also reads the Teamwork Graph (linked goals and pull requests) for that
issue, when available.

## What the app stores

- **One thing: the Bitbucket API token the site admin provides.** It is
  stored in Forge app storage, separately for each installation, with
  `kvs.setSecret` (encrypted at rest, readable only by this app's own
  backend), and is used only to call `api.bitbucket.org` for that site's
  repositories. It is never returned to any user, never shown in any
  answer, and never logged.

- **Nothing else is stored.** Jira, Confluence, and Bitbucket content is
  read on demand to produce a verdict and is not persisted. The app does
  not store names, email addresses, or any other personal data of users.

## What leaves the site, and when

- **The deterministic check uses no LLM.** The Jira panel and the MCP
  tools run in Forge functions. Your issue, decision, and PR content is
  read to produce the verdict and is not sent to any AI service. The only
  external call the app itself makes is to `api.bitbucket.org`.

- **The Rovo agent chat does use Atlassian's AI.** When you ask Rovo a
  question, it sends the tool results it needs (issue text, decision
  text, PR excerpts) to Atlassian's AI service so it can compose an
  answer. Atlassian states that this data may be transferred outside the
  site to third-party LLM providers (OpenAI, Anthropic, Google) to
  generate the response, under zero-retention agreements: those providers
  do not store or retain the data, cannot use it to train their models,
  and do not own it. Rovo follows your site's data residency for storage;
  where model processing happens depends on the provider — see
  Atlassian's list of data sub-processors. Cloud Enterprise customers can
  ask Atlassian to use Atlassian-hosted LLMs only.

  Sources: Atlassian, "Understand Rovo data handling and residency"
  (learning.atlassian.com) and the Atlassian Intelligence trust page
  (atlassian.com/trust/atlassian-intelligence).

## What the app shares

Nothing is sold or shared with third parties. Apart from the Rovo AI
service described above (only when you use the Rovo agent chat), the only
external service the app calls is `api.bitbucket.org`, using the
admin-provided token. The app contains no analytics and no tracking.

## Your choices

- The site admin can replace the stored token at any time by setting a
  new one through the app's `set-bitbucket-token` action (the new value
  overwrites the old one), or revoke the token in Bitbucket, which makes
  the stored copy stop working.
- The site admin can uninstall the app, which stops the app from reading
  anything immediately. Atlassian soft-deletes the app's Forge-hosted
  storage on uninstall and retains it for recovery (up to about 30 days
  under Atlassian's Standard Data Retention and Disposal policy) before
  destroying it. Reinstalling within 21 days can relink the old data on
  request to Atlassian support.

  Source: Atlassian, "Data lifecycle for Forge-hosted storage"
  (developer.atlassian.com).

## Contact

Questions about this policy: <nguyenlekimson54@gmail.com>.
