Short answers to common questions.

**Is it free?** Yes, licensed under the GNU AGPL v3.0 or later.

**Does it phone home?** No. It only contacts your SMTP server, the sign-in providers and, if you configure one, the object store you choose.

**Which flavour should I choose?** One binary and one image run as single-tenant (default), multi-tenant or Cluster (`SENDORA_FLAVOUR=single|multi|cluster`). Start with single-tenant; see [Choosing a flavour](https://github.com/sendora-app/sendora/blob/main/docs/CHOOSING-A-FLAVOUR.md).

**Can I run more than one instance for high availability?** Not with the single-tenant and multi-tenant flavours: they use SQLite with process-local locks, so run exactly one instance and make backups. The **Cluster** flavour (preview) runs several replicas on Kubernetes with PostgreSQL 18 on CloudNativePG that you operate yourself. It starts empty: there is no migration from a SQLite installation.

**How do I upgrade from 0.2 to 0.3?** Back up, then convert the database offline with `sendora-db upgrade-encryption` (multi-tenant: the platform database with `-platform`, then every tenant) and the stored files with `sendora-db files-reencrypt`. Until then 0.3 refuses the database and the old files. See [Upgrading from 0.2 to 0.3](Docker-Deployment#upgrading-from-02-to-03).

**Can I store files in S3, Azure or Google Cloud instead of on the disk?** Yes: an S3-compatible service (AWS, MinIO, R2, Wasabi, B2), Azure Blob Storage or Google Cloud Storage. Files are encrypted by Sendora before upload, so the provider only sees ciphertext under random names. Existing files can be migrated. The database stays on the volume. See [Storage backends](Storage-Backends).

**Does object storage change anything for existing installations?** No. `local` stays the default; nothing moves until you configure a backend and start a migration.

**Can one installation serve several organisations?** Yes, with the multi-tenant flavour: each organisation gets its own subdomain or custom domain, encrypted database, users, settings and storage, managed from a platform console that sees counts only. See [Multi-tenant](Multi-Tenant).

**Can organisations bring their own storage?** Yes. In multi-tenant mode each organisation can set up its own S3, Azure or GCS account; the platform can also offer a shared bucket or the local disk with a storage limit. The platform never sees the organisation's own storage configuration.

**How do I turn my installation into a multi-tenant platform?** Admin → Multi-tenant (conversion wizard, then *Restart now*), or offline with `sendora-db tenant-import`. You need wildcard DNS and TLS for `*.<base domain>`. Existing share links keep working when the old address is added as a custom domain. See [Conversion wizard](Multi-Tenant#conversion-wizard).

**Where is the `sendora-db` binary?** It is part of `sendora`. The image has `sendora-db` as a link to it; from source use `sendora db <command>` or create the link yourself.

**What is encrypted?** The whole database (SQLCipher, single-tenant and multi-tenant) and, inside it, every sensitive value of a tenant per column (AES-256-GCM): user names, e-mail addresses and password hashes, share and file names, settings and secrets, audit details and more. Share files are encrypted under the tenant's own `files` key. Administrators can rotate these keys under Admin → Keys. Not encrypted: IDs, timestamps, sizes and other metadata, upload staging parts and branding images. Nothing is end-to-end encrypted: the server holds the keys. See [Encryption](Encryption) and [ENCRYPTION.md](https://github.com/sendora-app/sendora/blob/main/docs/ENCRYPTION.md).

**What if I lose the key?** The database, its backups and the encrypted share files cannot be read anymore. Keep copies of the key in a safe place (`sendora-db shamir-split` can split it into shares for separate custody), and keep using the same key when you restore or move an instance.

**Can administrators see my shares?** No. Only the uploader can see, edit or delete a share and read its download history. Anyone with access to the server itself and the key can still read the data. The [audit log](Audit-Log) shows administrators and auditors when shares are created, changed or downloaded, but names them only as `share#N`.

**Why must everyone sign in again after upgrading to 0.1.5?** Tokens are now signed with separate derived keys, so old tokens stop working. Accounts and shares are not affected. See [Upgrading to 0.1.5](Upgrades-and-Backups#upgrading-to-015).

**Is there an audit log?** Yes: always on, tamper-evident, readable by administrators and a read-only auditor role, with export and forwarding to syslog or a webhook. See [Audit log](Audit-Log).

**Can I verify the image I run?** Release images are signed with cosign and carry provenance and SBOM attestations. See [Verifying release images](Security-Notes#verifying-release-images).

**Is Sendora GDPR / ISO 27001 compliant?** Software alone cannot be. Sendora offers access reviews, data export and erasure, and compliance documents to help an operator; see [Compliance and privacy](Compliance-and-Privacy).

**How big can uploads be?** The default limit is 2048 MB per share (`SENDORA_MAX_SHARE_SIZE`, in MB; 0 = no limit), within each user's storage quota. Uploads are chunked and resumable.

**Do guests need an account to upload to me?** No. Send an invitation or an open upload link; the share created from their upload belongs to you, and only you get its link.

**Can I translate it?** Yes, without rebuilding: download a language as JSON under Admin → Languages, translate, import. Ready-made files (including Japanese, German, French, Spanish, Italian, Portuguese, Polish, Frisian, Esperanto and a few fun ones) are in [custom-translations](https://github.com/sendora-app/sendora/tree/main/custom-translations).

**Can I use Microsoft 365 / Entra ID accounts?** Yes, single-tenant Entra ID, plus generic OpenID Connect, Google and GitHub.

**Why "vibe coded"?** The maintainer missed features in existing tools and built Sendora with an AI coding assistant. Reviews and contributions from experienced developers are very welcome.
