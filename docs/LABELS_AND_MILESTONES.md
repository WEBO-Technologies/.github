# Standardized Labels & Milestones Guide

Consistent labels and milestones keep issue triage, security remediation, and release tracking uniform across every **WEBO-Technologies** repository.

---

## 1. Recommended Label Taxonomy

Labels use structured `namespace:value` prefixes and restrained, high-contrast color codes aligned with WEBO Technologies' visual discipline.

### Priority Labels

| Label | Color | Description |
|---|---|---|
| `priority:critical` | `#B91C1C` | Immediate action required — severe outage or high-impact security defect |
| `priority:high` | `#C2410C` | Important issue scheduled for the current milestone |
| `priority:medium` | `#A16207` | Standard operational priority |
| `priority:low` | `#52565B` | Minor improvement or backlog item |

### Type Labels

| Label | Color | Description |
|---|---|---|
| `type:security` | `#17191D` | Security hardening, dependency remediation, or access-control improvement |
| `type:bug` | `#991B1B` | Verified technical defect or unintended behavior |
| `type:enhancement` | `#4D7C0F` | New capability or functional improvement |
| `type:documentation` | `#3F3F46` | Guides, templates, architecture notes, or README updates |
| `type:refactor` | `#52525B` | Internal code quality improvement without behavioral change |
| `type:dependencies` | `#71717A` | Package, runtime, or GitHub Actions version updates |

### Workflow Status Labels

| Label | Color | Description |
|---|---|---|
| `status:triage` | `#B5D94A` | Newly opened — awaiting initial review and prioritization |
| `status:in-progress` | `#65A30D` | Actively being worked on |
| `status:blocked` | `#7F1D1D` | Waiting on an external dependency, decision, or upstream fix |
| `status:needs-review` | `#404348` | Ready for technical or security peer review |

### Domain Area Labels

| Label | Color | Description |
|---|---|---|
| `area:cybersecurity` | `#17191D` | Security controls, detection rules, hardening, or assessment tooling |
| `area:ai-automation` | `#365314` | AI models, threat detection logic, or SOAR automation |
| `area:backend` | `#27272A` | APIs, services, databases, and server-side logic |
| `area:frontend` | `#3F3F46` | Web interfaces, styling, and UX |
| `area:mobile` | `#52525B` | iOS and Android client applications |
| `area:infrastructure` | `#2E3136` | CI/CD pipelines, containers, deployment, and configuration |

### Bootstrapping Labels via GitHub CLI (`gh`)

When creating a new repository, administrators can apply the baseline labels using:

```bash
REPO="WEBO-Technologies/<repository-name>"

gh label create "priority:critical" --repo "$REPO" --color "B91C1C" --description "Immediate action required — severe outage or high-impact security defect" --force
gh label create "priority:high"     --repo "$REPO" --color "C2410C" --description "Important issue scheduled for the current milestone" --force
gh label create "priority:medium"   --repo "$REPO" --color "A16207" --description "Standard operational priority" --force
gh label create "priority:low"      --repo "$REPO" --color "52565B" --description "Minor improvement or backlog item" --force

gh label create "type:security"      --repo "$REPO" --color "17191D" --description "Security hardening or remediation" --force
gh label create "type:bug"           --repo "$REPO" --color "991B1B" --description "Verified technical defect" --force
gh label create "type:enhancement"   --repo "$REPO" --color "4D7C0F" --description "New capability or functional improvement" --force
gh label create "type:documentation" --repo "$REPO" --color "3F3F46" --description "Documentation or template update" --force
gh label create "type:refactor"      --repo "$REPO" --color "52525B" --description "Internal refactoring without behavioral change" --force
gh label create "type:dependencies"  --repo "$REPO" --color "71717A" --description "Dependency or workflow version update" --force

gh label create "status:triage"       --repo "$REPO" --color "B5D94A" --description "Awaiting initial triage and prioritization" --force
gh label create "status:in-progress"  --repo "$REPO" --color "65A30D" --description "Actively in development" --force
gh label create "status:blocked"      --repo "$REPO" --color "7F1D1D" --description "Blocked by dependency or pending decision" --force
gh label create "status:needs-review" --repo "$REPO" --color "404348" --description "Ready for peer or security review" --force
```

---

## 2. Recommended Milestone Conventions

Use clear, date-anchored milestones to group deliverables and track progress cleanly:

| Pattern | When to Use | Example |
|---|---|---|
| `v<MAJOR>.<MINOR>.<PATCH>` | Versioned software, libraries, or public tools | `v1.0.0 — Initial Release` |
| `Q<N> <YYYY> — <Initiative>` | Quarterly organizational or security roadmaps | `Q1 2027 — Security Tooling Baseline` |
| `Phase <N> — <Deliverable>` | Scoped engineering delivery phases | `Phase 1 — Core API & Auth` |

### Milestone Hygiene Rules

- Every milestone must have a concise goal description and a realistic target due date.
- Close completed milestones promptly after releasing or verifying all linked issues and PRs.
- Carry unfinished items deliberately into the next milestone rather than leaving stale milestones open indefinitely.
