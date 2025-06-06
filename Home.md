# 📌 Overview

> **Note:** Most of the below links are currently non-functional and serve
> solely as placeholders. Once pages are added, the placeholder links will be
> removed.

This wiki provides documentation, conventions, and internal tooling references
to support development, testing, and deployment workflows across the Network Pro
stack.

---

## 📁 Sections

### 🛠 Setup & Tooling

- [Environment Requirements](Environment-Requirements.md)  
  Node, npm, version managers, OS-specific notes.
- [Editor Configuration](Editor-Configuration.md)  
  Workspace settings, recommended VS Code/VSCodium extensions.
- [Recommended VS Code Extensions](Recommended-Extensions.md)  
  Curated list of extensions to improve DX.
- [CLI Scripts Reference](CLI-Scripts.md)  
  `npm run` scripts explained with tips for usage.

### 🚧 Development

- [Local Development](Local-Development.md)  
  Running the project, debugging, hot reload, ENV_MODE behavior.
- [Testing & Audits](Testing-&-Audits.md)  
  Vitest, Playwright, Lighthouse, CI reports.
- [Styling & Components](Styling-&-Components.md)  
  Design system, reusable components, naming conventions.

### 🔍 Application Behavior

- [Tracking Preferences & Privacy Signals](Tracking-Preferences-&-Privacy-Signals.md)  
  How
  Network Pro handles consent logic, cookies, DNT/GPC, and reactive
  architecture.
- [Service Worker Lifecycle](Service-Worker-Lifecycle.md)  
  Overview of registration, installation, activation, and fetch handling for our
  PWA support.

### 🚀 CI/CD

- [GitHub Actions Workflows](CI-CD-Workflows.md)  
  How our deploy/audit pipelines are structured.
- [Versioning & Releases](Versioning-&-Releases.md)  
  Publishing, changelog generation, NPM tagging conventions.

### 🔐 PGP Usage

- [Getting Started with PGP](01-PGP-Howto.md)  
  Installing GPG, generating keys, and verifying signatures.
- [PGP on Windows](02-PGP-Windows.md)  
  Recommended tools and key management on Windows.
- [PGP for Email](03-PGP-Email.md)  
  Guidance for using PGP with email clients and services.

### 📚 Documentation Maintenance

- [Contributing to the Wiki](Contributing-to-the-Wiki.md)  
  Format, tone, and content guidelines for internal docs.
- [MkDocs Subsite Overview](MkDocs-Subsite.md)  
  How the public documentation repo is built and deployed.

---

## 📎 Related Repositories

- [Main Site (Web)](https://github.com/netwk-pro/netwk-pro.github.io)
- [Documentation Site](https://github.com/netwk-pro/docs)
- [Blog Subsite](https://github.com/netwk-pro/blog)
- [GitHub Wiki](https://github.com/netwk-pro/netwk-pro.github.io/wiki)

---

## 🤝 Contributing

If you're new to the project, start with
[Environment Requirements](Environment-Requirements.md) and
[Local Development](Local-Development.md).  
See [Contributing to the Wiki](Contributing-to-the-Wiki.md) for how to add or
edit content.

---
