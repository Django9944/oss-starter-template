# AGENTS.md

> Keep this file concise (recommended < 15,000 characters) so Coding Agents can load it whole without blowing context budgets. Put module-specific details in nested `<subdir>/AGENTS.md` files and leave only one-line pointers here. Every new rule should cite a concrete incident or failure mode.

## Product & Design Priorities

- **One owner per responsibility**: Authoritative state, schema parsing, and lifecycle cleanup belong to a single owning module. Callers consume parsed facts rather than re-interpreting raw inputs downstream.
- **Small core, extensible edges**: Do not add one-off provider hacks or bloated prompts into core. Route optional capabilities through plugin/adapter interfaces ([VISION.md](VISION.md)).
- **Trust boundaries**: Treat external inputs (files, network payloads, CLI arguments, target artifacts) as untrusted data. Validate once at the boundary; redact credentials only at egress.

## Architecture & Code Rules

- Dependency flow: `domain/contracts` -> `adapters/providers` -> `application/workflows` -> `cli/mcp/ui`. Never import outer layers from inner domain modules.
- Do not introduce speculative abstractions or compatibility shims for hypothetical edge cases. If an error occurs, fail visibly with actionable recovery guidance.
- Never mask type or lint issues with `@ts-nocheck`, `any` casts, or weakened assertions.
- Never hand-edit generated artifacts (`dist/`, generated schemas/catalogs); edit the source contract and regenerate.

## Verification & Toolchain Commands

Update these placeholders for the concrete tech stack (matching `.nvmrc` / `pyproject.toml` / `package.json`):

- Install dependencies: `<install command>`
- Fast check (typecheck + lint): `<lint / typecheck command>`
- Targeted unit/integration test: `<test command>`
- Full build: `<build command>`

### Verification Policy

1. Reproduce defects end-to-end before editing when feasible; confirm the test fails before the fix and passes after.
2. Never claim a command passed if you did not run it after your final edit. State any unrun or simulated scopes explicitly.
3. For visual/UI changes, capture sanitized before/after evidence before opening a PR.

## Pull Request & Human Accountability

- Follow Conventional Commits for PR titles: `feat|fix|docs|refactor|perf|test|build|ci|chore|revert(scope): concise outcome`.
- **Human ownership is mandatory**: AI agents must NEVER check or attest to human review/readiness checkboxes in PR descriptions on behalf of the human owner.
- Keep commits/PRs focused on one topic; never commit credentials, local scratch plans, or unrelated cleanups.
- **Language & localization**: Keep code identifiers, commit messages, PR titles, and engineering governance files in English. Keep user-facing documentation synchronized across [README.md](README.md) (Simplified Chinese) and [README.en.md](README.en.md) (English).

## Scoped Guides

- Contribution workflow & PR limits: [CONTRIBUTING.md](CONTRIBUTING.md)
- Product scope & won't-merge list: [VISION.md](VISION.md)
- Security boundary & threat model: [SECURITY.md](SECURITY.md)
- Community standards: [CODE_OF_CONDUCT.md](CODE_OF_CONDUCT.md)
