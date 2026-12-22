# Proof-Before-Merge skill

Use the MCP tools `merge-readiness`, `get-issue-with-decisions`, and
`check-pr-diff` before merging a Bitbucket pull request linked to a Jira
issue.

1. Call `merge-readiness` with the issue key and PR URL.
2. Treat any FAIL as NO-GO. Do not merge.
3. Treat UNKNOWN as NEEDS-MORE-EVIDENCE. Ask for the missing evidence.
4. Quote the checklist evidence links in your reply.
5. If decisions are STALE, ask the team to re-confirm the Confluence decision
   before merging.
6. After a GO, sign off in the panel so the evidence checklist and SHA-256
   receipt are stored, and post the verdict to the issue.

Migration checklist when a decision constraint blocks the merge:
- Identify the exact added line that violates the constraint.
- Replace it with the approved pattern named in the decision page.
- Re-run merge readiness and the native Bitbucket merge check.
- Sign off only after both pass.
