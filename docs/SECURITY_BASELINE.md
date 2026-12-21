# Organization & Repository Security Baseline

This governance baseline establishes practical, high-assurance GitHub security defaults tailored for **WEBO Technologies** as a specialized cybersecurity and technology team.

---

## 1. Identity & Access Control

| Control | Recommended Setting | Rationale |
|---|---|---|
| **Two-Factor Authentication (2FA)** | **Required** for all organization members and outside collaborators | Prevents account takeover across all repositories and administrative surfaces. *(Ensure every owner has 2FA + recovery codes enabled before toggling.)* |
| **Base Repository Permissions** | **No permission (`none`)** | Enforces least privilege; grant repository access explicitly via scoped teams rather than org-wide read access. |
| **Organization Owners** | **Minimum 2 trusted owners** (founder/co-founder continuity), strictly limited | Prevents single-account lockout while tightly restricting org-level administrative authority. |
| **Outside Collaborators** | **Admin-only invitation** (`members_can_invite_outside_collaborators: false`) | Prevents unauthorized external sharing of private or client-adjacent codebases. |
| **Team & Repository Access** | Role-based teams (e.g., `engineering`, `security-ops`, `maintainers`) | Simplifies onboarding, offboarding, and periodic access audits. |

---

## 2. Repository Governance Guardrails

| Control | Recommended Setting | Rationale |
|---|---|---|
| **Repository Creation** | **Restrict public repository creation to Owners** (allow private creation only if needed, or Owners-only for small teams) | Eliminates accidental public exposure of confidential code, internal docs, or client material. |
| **Repository Visibility Changes** | **Owners only** (`members_can_change_repo_visibility: false`) | Prevents a private repository from being switched to public without executive/security review. |
| **Repository Deletion & Transfer** | **Owners only** (`members_can_delete_repositories: false`) | Prevents accidental or unauthorized destruction of source code and audit history. |
| **Forking Private Repositories** | **Disabled** (`members_can_fork_private_repositories: false`) | Keeps private source code within controlled organization boundaries. |
| **GitHub Pages Creation** | **Owners only** (or explicitly reviewed public repos) | Prevents accidental public hosting of internal documentation or staging builds. |
| **Default Branch Name** | `main` | Consistent convention across all repositories and automation. |

---

## 3. Code Security & Supply Chain Controls

Enable the following free GitHub security controls for all public repositories (and private repositories where plan-supported):

- **Dependency Graph:** Enabled by default for new repositories.
- **Dependabot Alerts & Security Updates:** Enabled by default to detect and remediate vulnerable dependencies promptly.
- **Secret Scanning & Push Protection:** Enabled by default to block accidental commits of API keys, tokens, and private keys before they reach GitHub.
- **Private Vulnerability Reporting:** Enabled on public repositories so external researchers can submit advisories confidentially alongside [`SECURITY.md`](../SECURITY.md).
- **Verified Domain (`webotech.website`):** Configure DNS TXT domain verification in Organization Settings to display the official **Verified** badge on `github.com/WEBO-Technologies`.

---

## 4. Branch Protection & Rulesets (`main`)

Apply a default organization or repository ruleset targeting `main`:

- Require pull requests before merging (no direct pushes to `main`).
- Require at least **1 approving review** (dismiss stale approvals on new commits).
- Block **force pushes** and **branch deletion**.
- Require status checks / CI validation to pass when workflows are configured.
- Encourage signed commits (`GPG` or `SSH` commit signing) for maintainers.

---

## 5. GitHub Actions Hardening

- **Allowed Actions:** Allow official GitHub-verified actions and selected trusted actions rather than unrestricted third-party actions.
- **Action Pinning:** Pin third-party actions to full 40-character commit SHAs rather than mutable version tags.
- **Default `GITHUB_TOKEN` Permissions:** Set workflow default token permission to **Read-only (`contents: read`)** and grant write permissions explicitly per job only when required.
- **Pull Request Approvals:** Require maintainer approval before running workflows from first-time external contributors.
- **Secrets Management:** Store deployment/CI secrets strictly in GitHub Environments or Repository Secrets; never echo secrets in logs or commit `.env` files.
