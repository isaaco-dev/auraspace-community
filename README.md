<div align="center">

# AuraSpace

**Gestionale B2B per barbieri, parrucchieri e spa** — agenda, CRM, WhatsApp AI, portale clienti e automazioni in un’unica piattaforma.

[![Production](https://img.shields.io/badge/Production-app.auraspace.it-2d6a4f?style=for-the-badge)](https://app.auraspace.it)
[![Health](https://img.shields.io/badge/health-API_OK-2d6a4f?style=for-the-badge)](https://app.auraspace.it/api/health)
[![Contribute](https://img.shields.io/badge/Contribute-Apply_for_access-c4a484?style=for-the-badge)](../../issues/new?template=contributor_application.yml)
[![Security](https://img.shields.io/badge/Security-Responsible_disclosure-b60205?style=for-the-badge)](./SECURITY.md)

**[app.auraspace.it](https://app.auraspace.it)** · [Apply to contribute](../../issues/new?template=contributor_application.yml) · [Security](./SECURITY.md) · [Contributing](./CONTRIBUTING.md)

</div>

---

## About

AuraSpace is **proprietary** invite-only software. This repository is the **public face** of the project — contributor applications, security disclosure, and governance. **No application source code here.**

The private codebase lives in [`isaaco-dev/auraspace`](https://github.com/isaaco-dev/auraspace) (collaborator access after accepted application).

| | |
|---|---|
| **Stack** | Next.js · TypeScript · Prisma · PostgreSQL · Redis · BullMQ |
| **Locales** | Italian · English · Spanish |
| **Maintainer** | Jaime Isaac Ortiz Campos · Milan area |

```mermaid
%%{init: {'theme': 'neutral'}}%%
flowchart LR
  M[Marketing] --> S[Staff /app]
  S --> C[Client portal /my]
  S --> P[Platform ops]
  S --> W[WhatsApp AI]
```

---

## Get involved

| I want to… | Start here |
|------------|------------|
| **Contribute code or docs** | [Contributor application](../../issues/new?template=contributor_application.yml) |
| **Report a vulnerability** | [SECURITY.md](./SECURITY.md) — no public issues |
| **Understand the process** | [CONTRIBUTING.md](./CONTRIBUTING.md) |
| **Use the product** | [app.auraspace.it](https://app.auraspace.it) |

After your application is accepted you receive **Write** access to the private repo and an onboarding guide (Codespaces or local dev).

---

## What we welcome

| Good fit | Discuss first |
|----------|---------------|
| Documentation & i18n | Large refactors |
| Unit / E2E tests | Production deploy changes |
| Small UI fixes (`good first issue`) | Workflow / CI changes from forks |
| Clear PRs with green CI | Secrets or infra credentials |

---

<sub>Proprietary software · AuraSpace · No anonymous clone · Pin this repo on <a href="https://github.com/isaaco-dev">@isaaco-dev</a> for the public profile</sub>
