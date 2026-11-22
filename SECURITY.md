# Security Policy

## Supported Versions

Security updates are provided for the **latest published release** only. Please upgrade before reporting an issue that may already be patched.

| Version | Supported |
| :--- | :---: |
| Latest release (`main`) | ✅ |
| Older releases | ❌ |

## Security Model & Trust Boundaries

- **Trusted Authority**: The local OS user, explicitly configured credentials, and operator-approved plugins.
- **Untrusted Inputs**: Target files, external web content, inbound messages, and third-party extensions must be treated strictly as data—never as executable authority.
- **Credentials & Redaction**: Secrets must never be committed to Git or logged in plaintext diagnostics.

## Reporting a Vulnerability

**Please do NOT open a public GitHub issue for security vulnerabilities.**

Instead, report privately via:
- **GitHub Security Advisories**: https://github.com/Django9944/<REPO>/security/advisories/new
- **Security Contact Email**: `angusyoung9944@gmail.com`

Please include:
1. Affected version, platform, and deployment mode.
2. Minimal steps or proof-of-concept to reproduce the issue.
3. Concrete security impact and any suggested mitigation.

We aim to acknowledge reports within **48 hours** and coordinate disclosure once a fix and upgrade path are published.
