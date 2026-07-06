# Security Policy

## Reporting a vulnerability

If you find a security issue in this repository (leaked credential, vulnerable configuration, exploitable IaC pattern), please open a **private security advisory** via GitHub (Security → Advisories → Report a vulnerability) rather than a public issue.

## Secret handling in this repo

- No secrets are ever committed. Local values go in `.env` (gitignored); cloud secrets live in AWS Secrets Manager / SSM Parameter Store.
- All commits are scanned by gitleaks locally (pre-commit) and in CI (GitHub Actions).
- If a secret is ever found in history, it is treated as compromised and rotated immediately — removal from history alone is not sufficient.
