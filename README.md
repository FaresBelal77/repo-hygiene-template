# Repo Hygiene Template

Baseline security hygiene for all cloud/IaC repos. Every project repo (AWS Landing Zone, DevSecOps Pipeline, Zero Trust Implementation) starts from this template.

## What's included

| File | Purpose |
|---|---|
| `.gitignore` | Blocks Terraform state, `.terraform/`, keys (`*.pem`, `*.key`), `.env`, tfvars, cloud CLI configs |
| `.pre-commit-config.yaml` | Gitleaks secret scan + private-key/AWS-credential detection + Terraform fmt/validate on every commit |
| `.gitleaks.toml` | Extends default gitleaks rules with a Terraform hardcoded-secret rule and an allowlist for example files |
| `.github/workflows/gitleaks.yml` | Server-side scan on every push/PR — backstop if hooks are bypassed |
| `.env.example` | Pattern for local env vars; real `.env` is gitignored |
| `.gitattributes` | LF line-ending normalization (prevents Windows CRLF breaking hooks/CI) |
| `SECURITY.md` | Vulnerability reporting + secret-handling policy |

## One-time setup (per machine)

```bash
pip install pre-commit
```

## Setup per clone

```bash
pre-commit install          # activates hooks for this repo
pre-commit run --all-files  # optional: scan the whole repo once
```

After this, gitleaks runs automatically on every `git commit`. A commit containing a secret is **blocked before it ever reaches history**.

### Prerequisites & gotchas

- **Terraform hooks** (`terraform_fmt`, `terraform_validate`) require the Terraform binary installed, and `terraform_validate` needs `terraform init` run in the module directory first. In a repo with no `.tf` files, both hooks simply skip.
- **`.terraform.lock.hcl` is committed on purpose** — it pins provider versions and hashes (supply-chain integrity). Only `.terraform/` (the plugin cache) is ignored.
- **CI gitleaks on org repos**: `gitleaks-action` is free for personal accounts. If a repo lives in a GitHub *organization*, request a free license key at gitleaks.io and add it as the `GITLEAKS_LICENSE` repo secret.

## Using this template for a new project repo

**Option A — GitHub template (recommended):**
1. Push this repo to GitHub, then Settings → check **"Template repository"**.
2. For each project: **Use this template → Create a new repository**.

**Option B — clone and re-init:**
```bash
git clone <template-url> my-new-project
cd my-new-project
rm -rf .git && git init
pre-commit install
```

## If gitleaks blocks your commit

1. **Real secret?** Remove it, move it to `.env` / AWS SSM / Secrets Manager, and rotate the credential — assume it's burned.
2. **False positive?** Add a targeted allowlist entry in `.gitleaks.toml` (never disable the hook).
3. **Never** use `git commit --no-verify` to bypass — the CI workflow will fail the push anyway.

## Why this matters

Terraform state files store resource attributes — including secrets — in plaintext. A single committed `terraform.tfstate` or `.pem` file in a public portfolio repo is an instant credential leak. Defense in depth here: gitignore (prevention) → pre-commit gitleaks (local detection) → CI gitleaks (server-side backstop).
