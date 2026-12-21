# Contributing to WEBO Technologies

Thank you for your interest in contributing to **WEBO Technologies** projects. Every contribution must uphold our standards for clean architecture, security by design, documentation clarity, and strict confidentiality.

Before participating, please review our [Code of Conduct](./CODE_OF_CONDUCT.md) and [Security Policy](./SECURITY.md).

---

## Ways to Contribute

- **Bug Reports:** Submit clear, reproducible issues using the Bug Report form. *(Never post security vulnerabilities publicly — see [SECURITY.md](./SECURITY.md).)*
- **Feature & Enhancement Proposals:** Discuss design scope and architectural trade-offs in an issue before implementing large changes.
- **Documentation Improvements:** Clarify setup instructions, architecture notes, API references, and security guidance.
- **Code Contributions:** Submit focused, well-tested pull requests aligned with repository scope.

---

## Development Workflow

1. **Discuss First for Non-Trivial Changes:** Open or comment on an existing issue so scope and approach are aligned.
2. **Branch Cleanly from `main`:** Use descriptive branch names following our [Repository Standards](./docs/REPOSITORY_STANDARDS.md):
   - `feat/<short-description>`
   - `fix/<short-description>`
   - `sec/<short-description>`
   - `docs/<short-description>`
   - `refactor/<short-description>`
   - `chore/<short-description>`
3. **Keep Commits Focused:** Follow [Conventional Commits](https://www.conventionalcommits.org/):
   - `feat(auth): enforce strict token expiration validation`
   - `fix(api): sanitize pagination query bounds`
   - `sec(deps): upgrade vulnerable transitive package`
   - `docs(readme): clarify local environment setup`
4. **Verify Before Opening a PR:**
   - Run all unit, integration, lint, and type checks cleanly.
   - Confirm documentation and templates reflect any behavioral changes.
   - Complete every item in the Pull Request template, including the **Security & Privacy Checklist**.

---

## Mandatory Security & Confidentiality Gate

Pull requests **will not be merged** if they introduce any of the following:

- Hardcoded secrets, API keys, passwords, private keys, tokens, or session credentials.
- Private client names, engagement data, internal network details, or confidential operational documents.
- Unvalidated untrusted input, weakened authentication/authorization checks, or insecure defaults.
- Unexplained binary artifacts or unverified third-party dependencies.

---

## Code Review Standards

- All changes to protected branches require review and approval prior to merge.
- Keep pull requests small, single-purpose, and straightforward to audit.
- Respond constructively to technical and security review feedback.

---

**WEBO Technologies** · [webotech.website](https://webotech.website) · [webotech.ye@gmail.com](mailto:webotech.ye@gmail.com)
