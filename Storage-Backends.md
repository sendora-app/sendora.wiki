Where Sendora keeps the contents of shared files (since 0.2.0): the local data directory, an S3-compatible service, Azure Blob Storage or Google Cloud Storage. Files are always encrypted by Sendora before they leave the server.

See also: [Configuration](Configuration#object-storage) · [Encryption](Encryption) · [Multi-tenant](Multi-Tenant#storage-offers-and-limits) · [Upgrades and backups](Upgrades-and-Backups) · the full reference [`docs/STORAGE.md`](https://github.com/sendora-app/sendora/blob/main/docs/STORAGE.md)

## Overview

| Backend | `storage_backend` | Where files go |
|---|---|---|
| Local data directory (**default**) | `local` | `DATA_DIR/shares/<link id>/<index>_<name>`, exactly as before 0.2.0 |
| S3-compatible | `s3` | AWS S3, MinIO, Cloudflare R2, Wasabi, Backblaze B2 and other services that speak the S3 API |
| Azure Blob Storage | `azure` | A container in a storage account (block blobs) |
| Google Cloud Storage | `gcs` | A bucket, through the Cloud Storage JSON API |

| Property | What it means |
|---|---|
| Nothing changes by default | `local` stays the default; a data directory from 0.1.x is used as it is, byte for byte. |
| Encryption stays in Sendora | Every share file is encrypted (file format v2, chunked AES-256-GCM, per-file key derived from the database key) **before** it is uploaded. The store only receives ciphertext; the key never leaves the server. |
| Opaque object names | Objects are called `<prefix>files/<32 random hex>`; the name has no relation to the link ID, the file name or the share. The mapping lives only in the encrypted database. |
| Per-file location | Every file record names its location. Switching the backend or bucket only changes where **new** files go; earlier files stay readable until migrated. |
| A volume is still needed | The database, upload parts in progress, verified-download snapshots, branding images and local backups always stay in `DATA_DIR`. |

## Configure a backend

Open **Admin → Storage**, choose the backend, fill in the fields and use *Test connection* (writes, reads and deletes a small probe object). Saving a changed remote configuration runs the same test first; if it fails, nothing is saved. Every setting can also come from the deployment as `SENDORA_STORAGE_*` (read-only in the screen; secrets with `_FILE`), see [Configuration](Configuration#object-storage).

| Safeguard | Behaviour |
|---|---|
| Step-up | Changing storage settings, testing a connection and starting or cancelling a migration need a fresh re-authentication. |
| Audit | `storage_backend_changed`, `storage_connection_tested`, `storage_connection_test_failed`, `storage_migration_*`, `backup_remote_*`; secrets by name only. |
| Write-only secrets | The screen shows only whether a secret is stored. |
| Redirect protection | When a secret is stored, changing the endpoint, account or access key it belongs to requires typing the secret again, so a stored key cannot be sent to another server. |
| Plain HTTP | `http://` endpoints only for loopback, private and cluster-internal hosts (MinIO, Azurite or fake-gcs-server next to Sendora). |
| Start-up check | An incomplete or invalid configuration (for example `s3` without a bucket) stops the server with a message; reachability is not checked at start. |
| Slower transfers | A notice in Admin → Storage: after an upload each file is encrypted and copied to the store before the share is ready, and downloads read it back, so large files or a distant region take longer. |

### S3-compatible

| Setting | Meaning |
|---|---|
| `storage_s3_endpoint` | Empty for AWS S3; otherwise the service URL |
| `storage_s3_region` | Signing region (default `us-east-1`; `auto` for R2) |
| `storage_s3_bucket` | Bucket name (S3 naming rules) |
| `storage_s3_prefix` | Folder inside the bucket (default `sendora/`) |
| `storage_s3_path_style` | `true` for `https://host/bucket/key` (MinIO, most self-hosted services); `false` for AWS |
| `storage_s3_auth` | `static` (access key and secret key) or `default` (AWS default chain: environment, IRSA/web identity, EKS Pod Identity, ECS task role, instance profile) |
| `storage_s3_access_key`, `storage_s3_secret_key` | Static credentials; use `SENDORA_STORAGE_S3_SECRET_KEY_FILE` |

| Service | Endpoint | Region | Path style |
|---|---|---|---|
| AWS S3 | *(empty)* | the bucket's region | `false` |
| MinIO (same cluster) | `http://minio.minio.svc:9000` | `us-east-1` | `true` |
| Cloudflare R2 | `https://<account id>.r2.cloudflarestorage.com` | `auto` | `true` |
| Wasabi | `https://s3.eu-central-2.wasabisys.com` | `eu-central-2` | `false` |
| Backblaze B2 | `https://s3.eu-central-003.backblazeb2.com` | `eu-central-003` | `true` |

Files up to 8 MiB are one `PutObject`; larger files are multipart uploads with 8 MiB parts, aborted on failure so no parts are left behind.

### Azure Blob Storage

| Setting | Meaning |
|---|---|
| `storage_azure_account` | Storage account name |
| `storage_azure_container` | Container name |
| `storage_azure_endpoint` | Empty for `https://<account>.blob.core.windows.net/`; set for sovereign clouds, private endpoints or Azurite |
| `storage_azure_prefix` | Folder inside the container (default `sendora/`) |
| `storage_azure_auth` | `shared_key`, `sas` or `identity` (`DefaultAzureCredential`: AKS workload identity, managed identity, environment, Azure CLI) |
| `storage_azure_account_key`, `storage_azure_sas_token` | Secrets for `shared_key` and `sas` (write-only) |

Block blobs in 8 MiB blocks; the block list is committed only when every byte arrived.

### Google Cloud Storage

| Setting | Meaning |
|---|---|
| `storage_gcs_bucket` | Bucket name |
| `storage_gcs_endpoint` | Empty for `https://storage.googleapis.com`; only for an emulator |
| `storage_gcs_prefix` | Folder inside the bucket (default `sendora/`) |
| `storage_gcs_auth` | `service_account` (JSON key), `default` (Application Default Credentials, GKE workload identity) or `none` (emulators only) |
| `storage_gcs_credentials_json` | Service-account key (write-only; usually `SENDORA_STORAGE_GCS_CREDENTIALS_JSON_FILE`) |

## Credentials and permissions

Prefer an identity of the workload over long-lived keys.

| Provider | Options | Minimum permissions |
|---|---|---|
| AWS S3 | static key; or `default` (IRSA, EKS Pod Identity, instance profile) | `s3:PutObject`, `s3:GetObject`, `s3:DeleteObject`, `s3:AbortMultipartUpload` on `<bucket>/<prefix>*`; `s3:ListBucket` on the bucket limited to `<prefix>*` |
| S3-compatible | access key restricted to the bucket | read, write, delete and list on the bucket or prefix |
| Azure | `shared_key` (least preferred), container `sas`, or `identity` | **Storage Blob Data Contributor** on the container; a SAS needs read, add, create, write, delete and list, HTTPS only |
| GCS | service-account key or `default` | **roles/storage.objectUser** on the bucket (or `storage.objects.create`, `get`, `delete`, `list`) |

Credentials are stored in the SQLCipher-encrypted database, both as settings and with the location they were used with. Listing is used by `sendora-db verify-files` (orphan objects) and by pruning remote backups.

## What the provider can see

| Object | Content |
|---|---|
| `<prefix>files/<32 hex>` | One share file, encrypted |
| `<prefix>backups/sendora-encrypted-<date>-<time>-<random>.db` | Remote copy of a database backup (SQLCipher-encrypted), with `backup_remote_enabled` |
| `<prefix>probe/<16 hex>` | Probe object of a connection test (seconds) |

| The provider can see | The provider cannot |
|---|---|
| That objects exist, how many, when they are written, read and deleted, and from which address | Read file contents, file or share names, link IDs, descriptions, accounts or keys |
| Each object's size (plaintext size plus 53 bytes and 16 bytes per 64 KiB chunk), so approximate file sizes | Tell which files belong to the same share (names are random) |
| Read patterns (whole downloads, ranges for previews and resumed downloads) | Change a file unnoticed: a modified, truncated, reordered or swapped object is refused on download (409) and reported by `verify-files` |
| Size and age of database backups | Read the backups |

It **can** delete objects or serve an old version; for Sendora that is an availability problem, not a confidentiality problem.

## Locations and switching

Each distinct place (backend, endpoint, region, bucket or container, prefix) becomes a storage location the first time it is used, together with its configuration and credentials. Switching from S3 to Azure, or to another bucket, never breaks earlier files: they are read from their old location with the credentials stored for it. Keep the old bucket and its credentials valid until the migration has finished. Admin → Storage lists every location with its files and bytes and marks the current one.

## Migration

Migration copies every file that is not in the current location to the current location.

| Step | What happens |
|---|---|
| 1. Copy | Read the ciphertext from the old location and write it under a new random key |
| 2. Verify | Read the copy back completely: header, file ID, every GCM chunk tag, length and the SHA-256 recorded at upload |
| 3. Switch | Point the file record to the new location (only if the record did not change meanwhile) |
| 4. Delete | Delete the source (web job: after 15 minutes, so running downloads finish) |

Files uploaded before 0.1.2 (plain) are encrypted on the way. A file that fails stays readable in its old location and is counted as failed. Migration back to `local` restores the original layout.

| Way | How |
|---|---|
| Web interface | Admin → Storage → *Migrate files* (step-up). Runs in the background, shows progress (copied, failed, skipped, bytes) and can be cancelled. A restart interrupts it; start it again, finished files are not copied twice. |
| Command line | `sendora-db storage-migrate -source /data/sendora.db -data-dir /data -key-file <key> [-dry-run]` with the server stopped. Uses the database configuration overridden by the same `SENDORA_STORAGE_*` variables as the server, so a Kubernetes Job with the server's ConfigMap and Secret migrates to the same place. Audited (actor `sendora-db`); non-zero exit when a file failed. |

## Deletion and erasure

Deleting a file, share or user, expiry clean-up and GDPR erasure queue the remote object for deletion **in the same database transaction**, so no code path can forget an object. The queue is processed right away and at every maintenance run (every 10 minutes); failures are retried with a growing delay up to 6 hours. Admin → Storage shows pending deletions. Copies kept by the provider's versioning or soft delete remain until their retention ends: state that in your retention and erasure statements.

## Remote backup copies

| Setting | Effect |
|---|---|
| `backup_remote_enabled=true` | Every **automatic** daily backup (already SQLCipher-encrypted) is also uploaded to `<prefix>backups/` of the current backend. Needs a non-local backend. |
| `backup_keep` | Also applies to the remote copies; manual and pre-import backups are not copied. |

The database key is never uploaded: keep its separate backup. Share files are not part of a database backup; protect them with the provider's own durability features.

## Recommended bucket settings

| Topic | Recommendation |
|---|---|
| Access | Private only: S3 Block Public Access, Azure anonymous access off, GCS uniform access with public access prevention |
| Transport | Deny non-TLS requests; Azure *Secure transfer required*, minimum TLS 1.2 |
| Versioning / soft delete | On, with a retention that matches your deletion promises |
| Lifecycle | Abort incomplete multipart uploads after 1 day (S3); expire non-current versions; optionally expire old `backups/` objects |
| Provider encryption | SSE-S3/SSE-KMS, Azure SSE, GCS default encryption as an extra layer (Sendora does not depend on it) |
| Isolation | One bucket or prefix and one set of credentials per installation, least privilege, no other writers |
| Region | Choose it for your data-residency requirements; the provider is a sub-processor of encrypted data |
| Monitoring | Provider access logs; run `sendora-db verify-files` periodically (also lists orphan objects) |

## Kubernetes and network

| Topic | What to do |
|---|---|
| Egress | The example NetworkPolicy allows TCP 443 to any address except link-local, which covers AWS, Azure, GCS, R2, Wasabi and B2. A MinIO on port 9000 needs an extra rule. |
| Workload identity | Annotate the ServiceAccount (IRSA `eks.amazonaws.com/role-arn`; Azure `azure.workload.identity/client-id` plus the pod label `azure.workload.identity/use: "true"`; GKE `iam.gke.io/gcp-service-account`). GKE workload identity also needs egress to `169.254.169.254/32` port 80, which the example policy blocks. |
| Volume size | With an object store the volume only holds the database, local backups and temporary transfer data; size it for the largest concurrent uploads and verified downloads. |
| Examples | Commented storage settings in [`deploy/kubernetes.yaml`](https://github.com/sendora-app/sendora/blob/main/deploy/kubernetes.yaml). |

## Multi-tenant mode

In multi-tenant mode each tenant sets up its own storage under Admin → Storage, or uses what the platform offers; a new tenant has none and uploads are refused until it does. `SENDORA_STORAGE_*` is ignored there. See [Multi-tenant](Multi-Tenant#storage-offers-and-limits).
