<!---
title: Network Pro — Developer Wiki
description: Internal documentation and contributor onboarding resources.
author: Scott Lopez
last_updated: 2025-06-15
related: [_Footer.md, _Sidebar.md]
-->

# 🧠 Network Pro — Developer Wiki

> Internal documentation and contributor onboarding resources for the
> [Network Pro&trade; Web Presence](https://github.com/netwk-pro/netwk-pro.github.io)
> project.  
> **Note:** Most of the below links are currently non-functional and serve
> solely as placeholders. Once pages are added, the placeholder links will be
> removed.

---

## 📌 Overview

This wiki provides documentation, conventions, and internal tooling references
to support development, testing, and deployment workflows across the Network Pro
stack.

---

## 📁 Sections

### 🛠 Setup & Tooling

- [Environment Requirements](Environment-Requirements)  
  Node, npm, version managers, OS-specific notes.
- [Editor Configuration](Editor-Configuration)  
  Workspace settings, recommended VS Code/VSCodium extensions.
- [Recommended VS Code Extensions](Recommended-VS-Code-Extensions)  
  Curated list of extensions to improve DX.
- [CLI Scripts Reference](CLI-Scripts)  
  `npm run` scripts explained with tips for usage.

### 🚧 Development

- [Local Development](Local-Development)  
  Running the project, debugging, hot reload, ENV_MODE behavior.
- [Testing & Audits](Testing-&-Audits)  
  Vitest, Playwright, Lighthouse, CI reports.
- [Styling & Components](Styling-&-Components)  
  Design system, reusable components, naming conventions.

### 🔍 Application Behavior

- [Tracking Preferences & Privacy Signals](Tracking-Preferences-&-Privacy-Signals)  
  How
  Network Pro handles consent logic, cookies, DNT/GPC, and reactive
  architecture.
- [Service Worker Lifecycle](Service-Worker-Lifecycle)  
  Overview of registration, installation, activation, and fetch handling for our
  PWA support.

### 🚀 CI/CD

- [GitHub Actions Workflows](GitHub-Actions-Workflows)  
  How our deploy/audit pipelines are structured.
- [Versioning & Releases](Versioning-&-Releases)  
  Publishing, changelog generation, NPM tagging conventions.

### 🔐 PGP Usage

1. [Getting Started with PGP](Getting-Started-with-PGP)  
   Installing GPG, generating keys, and verifying signatures.
2. [PGP on Windows](PGP-on-Windows)  
   Recommended tools and key management on Windows.
3. [PGP for Email](PGP-for-Email)  
   Guidance for using PGP with email clients and services.

### 📚 Documentation Maintenance

- [Contributing to the Wiki](Contributing-to-the-Wiki)  
  Format, tone, and content guidelines for internal docs.
- [MkDocs Subsite Overview](MkDocs-Subsite)  
  How the public documentation repo is built and deployed.

---

## 🤝 Contributing

If you're new to the project, start with
[Environment Requirements](Environment-Requirements.md) and
[Local Development](Local-Development.md).  
See [Contributing to the Wiki](Contributing-to-the-Wiki.md) for how to add or
edit content.

---
