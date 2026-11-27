**Sendora** is a self-hosted, open-source file-sharing application: a Go backend with encrypted databases and a Vue 3 frontend, shipped as one executable and one container image (`ghcr.io/sendora-app/sendora:0.3.0`). The same binary runs three flavours: **single-tenant**, **multi-tenant** (both on SQLite with SQLCipher) and **Cluster** (several replicas on Kubernetes with PostgreSQL; preview). See [Choosing a flavour](https://github.com/sendora-app/sendora/blob/main/docs/CHOOSING-A-FLAVOUR.md).

![Share in grid view](https://raw.githubusercontent.com/sendora-app/sendora/main/docs/screenshots/share-gallery.png)

> Sendora is **vibe coded**: written with an AI coding assistant for a maintainer who is not a software developer, with automated tests and code reviews but **no independent security audit or penetration test**. Read [Security notes](Security-Notes) before exposing it to the internet.

**What's new:** see the [Release notes](Release-Notes) for the main features of each version (latest: 0.3.0). Upgrading from 0.2 needs an offline conversion: [upgrade notes](https://github.com/sendora-app/sendora/blob/main/docs/CHOOSING-A-FLAVOUR.md#upgrading-from-02-to-03).

## Install

| Way | Page |
|---|---|
| One `docker run` command (try it locally) | [Installation: Docker](Installation-Docker) |
| Docker Compose, optionally with automatic HTTPS | [Installation: Docker Compose](Installation-Docker-Compose) · [Docker deployment in depth](Docker-Deployment) |
| Kubernetes: minimal try-out | [Installation: Kubernetes](Installation-Kubernetes) |
| Kubernetes: production | [Kubernetes deployment](Kubernetes-Deployment) |
| Helm chart (every flavour) | [Helm chart](https://github.com/sendora-app/sendora/blob/main/docs/helm.md) |
| Cluster flavour (preview) | [Cluster quickstart](https://github.com/sendora-app/sendora/blob/main/docs/cluster/QUICKSTART.md) |
| Build from source | [Installation: From source](Installation-From-Source) |

## Run and administer

- [Configuration](Configuration): every server variable and setting, ConfigMap and secrets
- [Hardening guide](Hardening-Guide): secure production setup for Docker and Kubernetes
- [Accounts and authentication](Accounts-and-Authentication): users and roles, password policy, two-step verification, sessions, Microsoft Entra ID and other providers
- [Audit log](Audit-Log): tamper-evident audit log, auditor role, export, forwarding and verification
- [Compliance and privacy](Compliance-and-Privacy): access review, GDPR export and erasure, privacy and terms, compliance documents
- [Sharing and transfers](Sharing-and-Transfers): shares, guest uploads, limits and integrity
- [Email and notifications](Email-and-Notifications): SMTP, templates, mail languages
- [Translations](Translations): interface and mail languages, ready-made files
- [Storage backends](Storage-Backends): keep share files on S3, Azure Blob or Google Cloud Storage, encrypted before upload; migration and remote backups
- [Multi-tenant](Multi-Tenant): many organisations in one installation, platform console, storage offers, conversion and tenant import
- [Upgrades and backups](Upgrades-and-Backups) · [Encryption](Encryption) (per-column encryption, keys and rotation) · [Security notes](Security-Notes) · [Troubleshooting](Troubleshooting) · [FAQ](FAQ) · [Screenshots](Screenshots)

## Develop

Start with [Development setup](Development-Setup) and [Architecture](Architecture), then:

- Backend: [Code layout](Code-Layout) · [Request flow](Request-Flow) · [Authentication internals](Authentication-Internals) · [Data model and migrations](Data-Model-and-Migrations) · [Files, uploads and downloads](Files-Uploads-and-Downloads) · [Mail and background jobs](Mail-and-Background-Jobs) · [Configuration loader](Configuration-Loader)
- Frontend and tooling: [Frontend architecture](Frontend-Architecture) · [Internationalisation](Internationalisation) · [Testing](Testing) · [CI and releases](CI-and-Releases)
- Recipes: [How to extend](How-To-Extend)

## Features at a glance

- Resumable uploads of files and folders, readable share links, QR codes, previews and a gallery view
- Passwords, expiry and download limits per share; editing existing shares
- Reverse shares: let guests upload to you through an invitation or open link
- Local accounts with quotas, two-step verification (authenticator app, passkeys, security keys) and policies, password screening, maximum age and history, session overview, account disable
- Sign-in with Microsoft Entra ID, OpenID Connect, Google and GitHub
- Encrypted databases (SQLCipher) with a tenant's personal data and share details also encrypted per column under keys the tenant can rotate; encrypted share files; verified backups
- Share files on the local disk or in S3-compatible, Azure Blob or Google Cloud Storage, always encrypted before upload, with verified migration
- Optional multi-tenancy: many organisations on their own (sub)domains with separate encrypted databases, a platform console and bring-your-own storage
- Cluster flavour (preview): several web and controller replicas on Kubernetes with PostgreSQL on CloudNativePG; the master key stays in the controllers, tenants can supply their own key
- Admin screens for users, settings, branding, themes, email templates, languages and security
- Always-on, tamper-evident audit log with a read-only auditor role, export, off-host forwarding (stdout, syslog, webhook) and offline verification
- Access review, personal data export and erasure, step-up re-authentication and an administrator IP allowlist
- Signed release images (cosign) with provenance and SBOM attestations for amd64 and arm64; Kubernetes manifests and a Helm chart with Pod Security "restricted"; recommended NetworkPolicies as separate files (they depend on your CNI)
- Every setting configurable through environment variables or a Kubernetes ConfigMap
- Interface and emails translatable through JSON files ([examples](https://github.com/sendora-app/sendora/tree/main/custom-translations))

The repository's [docs](https://github.com/sendora-app/sendora/blob/main/docs/README.md) hold the reference documentation (configuration, encryption, storage, multi-tenant, Helm, Cluster, compliance); this wiki adds guides and developer pages.
