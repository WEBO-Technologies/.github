# Repository Standards & Conventions

This document defines the naming, metadata, documentation, branching, and confidentiality standards for all repositories under the **WEBO-Technologies** GitHub organization.

---

## 1. Repository Naming Conventions

All repository names must be:

- **Lowercase `kebab-case`** (`a-z`, `0-9`, hyphens `-` only — no underscores, spaces, or mixed casing).
- **Clear, purpose-driven, and self-explanatory** — avoid personal initials, temporary labels (`test`, `final`, `v2-new`), or ambiguous abbreviations.
- **Scoped by domain prefix** where helpful for portfolio clarity:

| Prefix | Domain | Example |
|---|---|---|
| `sec-` | Defensive security tools, scanners, or libraries | `sec-url-analyzer` |
| `soc-` | SOC playbooks, detection rules, or SOAR automation | `soc-detection-rules` |
| `dfir-` | Forensics utilities and incident response playbooks | `dfir-triage-kit` |
| `ai-` | Applied AI models, pipelines, and intelligent automation | `ai-anomaly-triage` |
| `web-` | Web platforms, portals, and frontend applications | `web-corporate-site` |
| `app-` | Mobile applications (`iOS` / `Android`) | `app-client-portal` |
| `lab-` | Safe, isolated cybersecurity training labs & exercises | `lab-web-security-basics` |
| `docs-` | Public technical references, guides, and specifications | `docs-security-handbook` |
| `infra-` | Infrastructure-as-Code, container baselines, CI templates | `infra-hardening-baselines` |

---

## 2. Repository Description Conventions

Every repository must include a crisp English GitHub description following these rules:

- **Length:** `60–120` characters (fits cleanly on organization cards and mobile without truncation).
- **Structure:** `<What it is> for <purpose / domain>` (active, technical, factual).
- **Tone:** Direct, professional, zero marketing hype, zero emojis.

**Good examples:**
- `Organization profile, community health defaults, and engineering standards for WEBO Technologies.`
- `Automated URL and email threat indicator analysis utility for SOC triage workflows.`
- `Isolated hands-on lab modules for WEBO Technologies' Cybersecurity in Action curriculum.`

**Avoid:**
- `My project`, `Test repo`, `Best #1 cyber tool!!!`, or blank descriptions.

---

## 3. Repository Topics Taxonomy

Assign `3–7` lowercase hyphenated GitHub Topics per repository to maintain clean discoverability:

- **Core brand / domain:** `cybersecurity`, `security-engineering`, `soc`, `soar`, `dfir`, `network-security`, `appsec`, `ai-security`, `security-automation`
- **Engineering stack:** `python`, `typescript`, `javascript`, `flutter`, `docker`, `api`, `secure-by-design`
- **Education & governance:** `cybersecurity-training`, `security-awareness`, `documentation`, `standards`

---

## 4. Visibility & Confidentiality Classification

**Default posture: Private unless explicitly cleared for public release.**

| Classification | Allowed Visibility | Examples |
|---|---|---|
| **Public** | `Public` | Organization `.github` repo, approved open-source utilities, sanitized training labs, public docs |
| **Internal Engineering** | `Private` | Unreleased prototypes, internal tooling, company infrastructure configs |
| **Client & Restricted** | `Private` *(never public)* | Client software deliverables, security assessment outputs, NDA-governed engagements |

### Mandatory Pre-Publish Gate (Before Making Any Repository Public)

1. Verify zero hardcoded credentials, API keys, tokens, `.env` files, or private certificates exist anywhere in **git history** (not just `HEAD`).
2. Verify zero client names, internal IP addresses, private domains, personal phone numbers, or internal governance/financial files are present.
3. Confirm a clean `README.md` (derived from [`templates/README.template.md`](../templates/README.template.md)) and an explicit `LICENSE` file exist.
4. Confirm Secret Scanning, Push Protection, and Dependabot alerts are enabled.

---

## 5. Branching & Commit Standards

- **Default branch:** `main` (always deployable/releasable; protected against direct force-push and deletion).
- **Working branches:** `<type>/<short-kebab-summary>` using `feat/`, `fix/`, `sec/`, `docs/`, `refactor/`, `chore/`.
- **Commits:** Follow [Conventional Commits](https://www.conventionalcommits.org/): `<type>(<optional-scope>): <imperative summary>`.
- **Commit Hygiene:** Keep commits atomic; never commit generated build artifacts (`dist/`, `node_modules/`, `__pycache__/`, `.venv/`).
