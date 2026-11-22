<!--
Required PR title format: <type>(<optional-scope>): <concise user-facing outcome>
Allowed types: feat, fix, docs, refactor, perf, test, build, ci, chore, revert
Good: fix(cli): keep existing config backup when setup aborts
Bad: fix: add null check / Update file
Keep "Allow edits from maintainers" enabled on fork PRs.
-->

Closes #<!-- issue-number (or remove if N/A) -->

## What Problem This Solves

<!-- Describe the concrete user, operator, or contributor problem in 1–3 plain sentences.
Could someone who hasn't read the diff understand what was broken or missing? -->

## User Impact & Approach

<!-- Lead with the observable outcome or user benefit; for internal-only changes, state "No user-visible change."
Highlight any breaking changes, migrations, config updates, or remaining risks. -->

## Evidence & Validation Performed

<!-- List only commands/checks you actually ran after your final edit and their observed outcomes.
For UI changes, include before/after screenshots. Keep long logs in <details>. -->

- `<test or lint command>` — `<observed result>`

## Author Readiness (Human Owner Sign-Off Required)

<!-- AI agents MUST leave this section unchecked for the human owner to review and attest. -->

Human owner: <!-- @GitHub-handle -->

- [ ] I reviewed the complete final diff, understand the edge cases, and take full responsibility for this PR (including any AI-assisted work).
- [ ] I ran the relevant checks above after my final edit and recorded any remaining proof gaps honestly.
- [ ] I checked the diff for secrets, unrelated cleanup, and alignment with `VISION.md`.
