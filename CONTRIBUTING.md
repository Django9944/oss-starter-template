# Contributing to {{PROJECT_NAME}}

Thanks for helping build `{{PROJECT_NAME}}`! Please review [VISION.md](VISION.md) and our [Code of Conduct](CODE_OF_CONDUCT.md) before proposing major changes so your effort aligns with the project scope and community standards.

## Issue, PR & Support Routing

| Situation | Where to go | Notes |
| :--- | :--- | :--- |
| Usage question / setup help | [GitHub Discussions](https://github.com/Django9944/<REPO>/discussions) | Do not open a Bug Issue for support questions; [Discord @angusyoung9944](https://discord.com/users/953288159876239420) |
| Bug or regression | [Bug Report Form](https://github.com/Django9944/<REPO>/issues/new?template=bug_report.yml) | Include version, OS, minimal repro, and observed evidence |
| New feature / architecture change | [Feature Request](https://github.com/Django9944/<REPO>/issues/new?template=feature_request.yml) | Align on scope first before writing large PRs |
| Security vulnerability | [SECURITY.md](SECURITY.md) | **Never** disclose security bugs in public issues |
| Ready code / docs fix | [Pull Requests](https://github.com/Django9944/<REPO>/pulls) | One PR = one focused change; link `Fixes #<issue>` |

## Contribution Boundaries & PR Limits

- **Scope alignment**: Check the "What We Will Not Merge" list in [VISION.md](VISION.md). Optional integrations belong in external plugins rather than core.
- **No unrequested refactor-only PRs**: Do not submit pure style/refactor PRs or speculative fixes for already-tracked CI flakes.
- **Open PR cap**: Authors should avoid opening large batches of unreviewed PRs simultaneously.
- **Allow maintainer edits**: Keep **Allow edits by maintainers** enabled on fork PRs so maintainers can help land urgent fixes.

## AI-Assisted Contributions (Human Ownership Policy)

AI-assisted PRs are welcome, **provided a human takes full responsibility for the complete submission**:

1. You must personally read the final diff, understand the approach and edge cases, and explain why it fits the codebase.
2. Provide real verification evidence (commands run after your final edit and observed output). Do not claim unrun tests or simulated results as passing.
3. **Human readiness sign-off**: AI agents must NOT check or attest to the **Author readiness** section in the PR template on a human's behalf.

## Pull Request Checklist

1. **Conventional Title**: PR titles must match `<type>(<optional-scope>): <concise user-facing outcome>` (enforced by CI).
   - Allowed types: `feat`, `fix`, `docs`, `refactor`, `perf`, `test`, `build`, `ci`, `chore`, `revert`.
   - Good: `fix(cli): preserve user config backup when setup aborts`
   - Bad: `Update files` or `fix: null check`
2. **Local Validation**:
   - `<install command>`
   - `<lint / typecheck command>`
   - `<test command>`
3. **Do not hand-edit `CHANGELOG.md`** if release automation is enabled.
