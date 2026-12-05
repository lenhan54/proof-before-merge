# Privacy Policy — Proof-Before-Merge

Last updated: 5 December 2026.

Proof-Before-Merge is a Forge app for Atlassian Cloud (a Rovo agent, MCP tools, and a Jira issue panel) built for the Codegeist 2026 hackathon. It checks whether a Bitbucket pull request is ready to merge, against its Jira issue and the team's Confluence decisions.

## What the app accesses

When you ask it a merge-readiness question, the app reads, only inside the Atlassian site where it is installed:

- the Jira issue you name (summary, status, priority, assignee);
- Confluence pages that mention that issue key (decision pages);
- the Bitbucket pull request you name (title, branch, file list, and diff).

It also reads the Teamwork Graph (linked goals and pull requests) for that issue, when available.

## What the app stores

- **One thing: the Bitbucket API token the site admin provides.** It is stored in Forge app storage, separately for each installation, and is used only to call `api.bitbucket.org` for that site's repositories. It is never returned to any user, never shown in any answer, and never logged.
- **Nothing else is stored.** Jira, Confluence, and Bitbucket content is read on demand to produce a verdict and is not persisted. The app does not store names, email addresses, or any other personal data of users.

## What the app shares

Nothing is sold or shared with third parties. The only external service the app calls is `api.bitbucket.org`, using the admin-provided token above. The app contains no analytics and no tracking.

## Your choices

The site admin can remove the stored token at any time by setting a new one through the app's `set-bitbucket-token` action, or uninstall the app, which removes its stored data for that site.

## Contact

Questions about this policy: nguyenlekimson54@gmail.com.
