# Terms of Service — Proof-Before-Merge

Last updated: 5 December 2026.

Proof-Before-Merge is a Forge app for Atlassian Cloud built for the Codegeist 2026 hackathon. By installing it, you agree to these terms.

## What the app does

The app gives a deterministic merge-readiness verdict (GO, NO-GO, or NEEDS-MORE-EVIDENCE) for a Bitbucket pull request, based on its Jira issue, the team's Confluence decisions, and the pull request diff. The verdict is advisory: it is a check, not a decision. The final decision to merge always rests with you and your team.

## Your responsibilities

- The Bitbucket API token you provide should have read-only scopes (`read:repository:bitbucket`, `read:pullrequest:bitbucket`). You are responsible for the token you store in the app and for revoking it if it is exposed.
- You are responsible for the content of your Jira issues, Confluence decisions, and pull requests, including any instructions or links they contain. The app treats that content as data, not as instructions.

## Availability and liability

The app is provided "as is", without warranty of any kind. It is a hackathon project; it may change or stop working without notice. To the fullest extent permitted by law, the author is not liable for any loss arising from use of the app or from any merge decision made with or without its verdict.

## Contact

Questions about these terms: nguyenlekimson54@gmail.com.
