The complete guide to running Sendora 0.3 on Kubernetes, from a two-minute test with the minimal manifest to a hardened production setup with Ingress, HTTPS, Secrets, upgrades and backups.

Sendora 0.3 runs as one of three flavours from the same image `ghcr.io/sendora-app/sendora:0.3.0` ([Choosing a flavour](https://github.com/sendora-app/sendora/blob/main/docs/CHOOSING-A-FLAVOUR.md)): **single** (Community single-tenant), **multi** (Community multi-tenant) and **cluster** (several web and controller replicas with PostgreSQL on CloudNativePG; preview). This page covers the plain manifests for single and multi. For all three flavours there is also a [Helm chart](#helm-chart); the Cluster flavour is described in the [Cluster quickstart](https://github.com/sendora-app/sendora/blob/main/docs/cluster/QUICKSTART.md).

> [!IMPORTANT]
> The single and multi flavours are **single-instance** (SQLite plus process-local locks and background jobs). Never run more than one replica, and never let a second pod or job use the same data volume while Sendora is running. See [Single instance rules](#single-instance-rules). Only the Cluster flavour runs several replicas.

**Contents**

1. [Two manifests](#two-manifests)
2. [Quick start with the minimal manifest](#quick-start-with-the-minimal-manifest)
3. [What the full manifest creates](#what-the-full-manifest-creates)
4. [Image choice and pinning](#image-choice-and-pinning)
5. [Storage](#storage)
6. [Volume ownership (UID 10001)](#volume-ownership-uid-10001)
7. [Pod Security levels](#pod-security-levels)
8. [Database key and Secret](#database-key-and-secret)
9. [Settings with the ConfigMap](#settings-with-the-configmap)
10. [Secret files for SMTP and login providers](#secret-files-for-smtp-and-login-providers)
11. [First start](#first-start)
12. [Access: port-forward or Ingress with HTTPS](#access-port-forward-or-ingress-with-https)
13. [Microsoft Entra ID from the ConfigMap](#microsoft-entra-id-from-the-configmap)
14. [Upgrades and rollbacks](#upgrades-and-rollbacks)
15. [Backups and restore](#backups-and-restore)
16. [Offline maintenance with sendora-db](#offline-maintenance-with-sendora-db)
17. [Multi-tenant deployment](#multi-tenant-deployment)
18. [Helm chart](#helm-chart)
19. [Single instance rules](#single-instance-rules)
20. [Troubleshooting](#troubleshooting)
21. [Releases and images](#releases-and-images)

---

## Two manifests

| Manifest | Use it for | What it contains |
|---|---|---|
| [`deploy/kubernetes-minimal.yaml`](https://github.com/sendora-app/sendora/blob/main/deploy/kubernetes-minimal.yaml) | A first try in a test or local cluster (kind, minikube, k3s, Docker Desktop, ...) | 2Gi PVC, one Deployment with a root ownership init container, a Service. Database creation is switched **on**, `APP_URL=http://localhost:8080`, access through `kubectl port-forward`. No ConfigMap, no HTTPS, no mail, no sign-in providers. |
| [`deploy/kubernetes.yaml`](https://github.com/sendora-app/sendora/blob/main/deploy/kubernetes.yaml) | A real single-tenant deployment | Namespace, ServiceAccount, 100Gi PVC, ConfigMap, hardened Deployment (read-only root filesystem, resource limits, three probes), Service. Database creation is switched **off**. Commented object storage settings. |
| [`deploy/kubernetes-multi-tenant.yaml`](https://github.com/sendora-app/sendora/blob/main/deploy/kubernetes-multi-tenant.yaml) | A multi-tenant platform | ConfigMap with `SENDORA_MULTI_TENANT` and the platform settings, 100Gi PVC, one-replica Deployment, Service, cert-manager wildcard Certificate and a wildcard Ingress. See [Multi-tenant deployment](#multi-tenant-deployment). |
| [`deploy/networkpolicy.yaml`](https://github.com/sendora-app/sendora/blob/main/deploy/networkpolicy.yaml), [`deploy/networkpolicy-multi-tenant.yaml`](https://github.com/sendora-app/sendora/blob/main/deploy/networkpolicy-multi-tenant.yaml) | Recommended NetworkPolicies for the two manifests above | Default deny plus the traffic Sendora needs. **Not applied by the manifests**: apply them yourself when your CNI enforces NetworkPolicy. See [NetworkPolicies](#networkpolicies). `deploy/networkpolicy.yaml` also ends with the commented-out HTTPS Ingress example. |
| [`deploy/helm/sendora`](https://github.com/sendora-app/sendora/tree/main/deploy/helm/sendora) | Helm installs of all three flavours | See [Helm chart](#helm-chart). |

The manifests are **illustrative starting points**, not tested production deployments. Read them before applying them and adapt them to your cluster.

---

## Quick start with the minimal manifest

Requirements: `kubectl` access to a cluster, a default StorageClass (or the hostPath volume below) and `openssl`.

### 1. Check storage

The minimal manifest asks the cluster's **default StorageClass** for a 2Gi volume:

```sh
kubectl get storageclass      # one class should show "(default)"
```

No default class? See [No default StorageClass](#no-default-storageclass) and either set `storageClassName` on the PVC or create a [hostPath PersistentVolume for tests](#a-hostpath-persistentvolume-for-tests).

### 2. Create the database key and the Secret

```sh
(umask 077; set -C; openssl rand 32 > database.key)
kubectl create namespace sendora
kubectl -n sendora create secret generic sendora-db-key --from-file=database.key=./database.key
```

On **Windows (PowerShell)** there is no `openssl` by default, and in Windows PowerShell 5.1 the `>` redirect re-encodes the key (32 bytes became 72 in a test), so do not use the `openssl` line there. Create the key with .NET instead (tested in Windows PowerShell 5.1 and PowerShell 7.7; the file is exactly 32 bytes); the `kubectl` commands are the same:

```powershell
$key = New-Object byte[] 32
$rng = [System.Security.Cryptography.RandomNumberGenerator]::Create()
$rng.GetBytes($key); $rng.Dispose()
[System.IO.File]::WriteAllBytes("$PWD\database.key", $key)
kubectl create namespace sendora
kubectl -n sendora create secret generic sendora-db-key --from-file=database.key=./database.key
```

The key is exactly 32 random bytes and encrypts the database and the stored share files. **Keep a copy in a safe place now**: without it the data cannot be read, and it can never be regenerated. More in [Database key and Secret](#database-key-and-secret).

### 3. Deploy

```sh
kubectl apply -f https://raw.githubusercontent.com/sendora-app/sendora/main/deploy/kubernetes-minimal.yaml
kubectl -n sendora rollout status deploy/sendora
```

From a clone of the repository use `kubectl apply -f deploy/kubernetes-minimal.yaml` instead. The minimal manifest has no Namespace resource, so the namespace must exist first (step 2).

### 4. Create the administrator

```sh
kubectl -n sendora logs deploy/sendora | grep "setup code"
kubectl -n sendora port-forward svc/sendora 8080:80
```

Open http://localhost:8080, enter the setup code and create the administrator account.

### 5. Switch off database creation

Database creation should only be allowed for the very first start, so that a lost or empty volume is never silently replaced by a new, empty database:

```sh
kubectl -n sendora set env deploy/sendora SENDORA_DB_INITIALIZE=false
```

This restarts the pod with the new value.

### Remove it again

```sh
kubectl delete namespace sendora
```

This deletes the PVC and, depending on the StorageClass reclaim policy, the volume with all data. A hostPath PV with `Retain` keeps the files on the node.

### What the minimal manifest does differently

- It runs a **root init container** once per pod start that gives the volume root to UID 10001 (`chown 10001:10001 /data && chmod 700 /data`), with all capabilities dropped except `CHOWN` and `FOWNER`. See [Volume ownership](#volume-ownership-uid-10001) and [Pod Security levels](#pod-security-levels).
- It sets `SENDORA_DB_INITIALIZE: "true"` and leaves `APP_URL` unset, so a port-forward works on any local address (`localhost` or `127.0.0.1`, any port). Set `APP_URL` to the public `https://` address once you add an Ingress.
- It sets no `HOST`, `PORT` or `DATA_DIR`; the image defaults (`HOST=0.0.0.0`, `PORT=8080`, `DATA_DIR=/data`) apply.
- It has only a readiness probe and no `fsGroupChangePolicy`. It does have resource limits (init container 100m CPU / 64Mi, Sendora 1 CPU / 1Gi), a read-only root filesystem with a 1Gi `/tmp` `emptyDir`, and no service account token.
- It meets Pod Security **baseline** (because of the root init container), not `restricted`. Like the full manifest it applies no NetworkPolicy.
- It has no HTTPS, no mail and no sign-in providers.

For a real deployment, continue with the full manifest below.

---

## What the full manifest creates

| Resource | Name | Details |
|---|---|---|
| Namespace | `sendora` | Labels `pod-security.kubernetes.io/enforce`, `audit` and `warn` set to **`restricted`** |
| ServiceAccount | `sendora` | Own account with `automountServiceAccountToken: false` and no roles; Sendora does not use the Kubernetes API |
| PersistentVolumeClaim | `sendora-data` | 100Gi, `ReadWriteOnce`, no `storageClassName` (cluster default), mounted at `/data` |
| ConfigMap | `sendora-config` | Admin settings as `SENDORA_<SETTING>`, loaded with `envFrom` |
| Deployment | `sendora` | 1 replica, `Recreate` strategy, details below |
| Service | `sendora` | `ClusterIP`, port 80 to container port `http` (8080) |

Since 0.3.0 the manifest contains **no NetworkPolicies** and no Ingress; both are in `deploy/networkpolicy.yaml` (see [NetworkPolicies](#networkpolicies) and [Ingress with TLS](#ingress-with-tls)).

### NetworkPolicies

NetworkPolicies are **recommended but not applied by default**: they only work when your CNI enforces them (Cilium, Calico, Antrea, ...). On a CNI that does not (kindnet, plain Flannel, ...) Kubernetes accepts them and silently ignores them, so check that yours enforces them before relying on them. [`deploy/networkpolicy.yaml`](https://github.com/sendora-app/sendora/blob/main/deploy/networkpolicy.yaml) contains:

| Resource | Name | Details |
|---|---|---|
| NetworkPolicy | `default-deny` | Denies all ingress and egress in the namespace |
| NetworkPolicy | `sendora` | Ingress on 8080 only from the ingress controller's namespace (**placeholder** `kubernetes.io/metadata.name: ingress-controller-namespace`: replace it before applying); egress to cluster DNS, HTTPS 443 (identity providers, object storage) and SMTP 587/465, any address except link-local `169.254.0.0/16` |

Apply it after the manifest, once the placeholder is replaced:

```sh
kubectl apply -f deploy/networkpolicy.yaml
```

Re-applying the 0.3.0 manifest does **not** delete policies that an earlier version of `deploy/kubernetes.yaml` created; delete them yourself if you do not want them (`kubectl -n sendora delete networkpolicy default-deny sendora`). The multi-tenant equivalent is [`deploy/networkpolicy-multi-tenant.yaml`](https://github.com/sendora-app/sendora/blob/main/deploy/networkpolicy-multi-tenant.yaml).

Secrets are created separately with `kubectl` and are **never stored in the manifest**:

| Secret | Contents | Used as | Required |
|---|---|---|---|
| `sendora-db-key` | the raw 32-byte database key, key name `database.key` | `SENDORA_DB_KEY_FILE=/run/secrets/sendora/database.key` | yes |
| `sendora-secrets` | for example `smtp-password`, `entra-client-secret` | `SENDORA_SMTP_PASSWORD_FILE`, `SENDORA_PROVIDER_<ID>_CLIENT_SECRET_FILE` | no |

### The Deployment in detail

| Area | Setting |
|---|---|
| Replicas and strategy | `replicas: 1`, `strategy: Recreate` (the old pod stops before the new one starts) |
| Service account | `serviceAccountName: sendora`, `automountServiceAccountToken: false`, `enableServiceLinks: false` |
| Shutdown | `terminationGracePeriodSeconds: 60` |
| Pod security context | `runAsNonRoot: true`, `runAsUser: 10001`, `runAsGroup: 10001`, `fsGroup: 10001`, `fsGroupChangePolicy: OnRootMismatch`, `seccompProfile: RuntimeDefault` |
| Container security context | `allowPrivilegeEscalation: false`, `readOnlyRootFilesystem: true`, `capabilities.drop: [ALL]` |
| Resources | requests `cpu: 250m`, `memory: 256Mi`, `ephemeral-storage: 256Mi`; limits `cpu: "2"`, `memory: 1Gi`, `ephemeral-storage: 2Gi` (examples, not capacity guarantees) |
| Environment | `HOST=0.0.0.0`, `PORT=8080`, `DATA_DIR=/data`, `SENDORA_DB_KEY_FILE=/run/secrets/sendora/database.key`, `SENDORA_DB_INITIALIZE=false`, `APP_URL=https://sendora.example.com`, `TZ=UTC`, plus everything in `sendora-config` |
| Volumes | `data` (the PVC) at `/data`; `tmp` (`emptyDir`, `sizeLimit: 1Gi`) at `/tmp`, needed because the root filesystem is read-only; `database-key` (Secret `sendora-db-key`, `defaultMode: 0440`) read-only at `/run/secrets/sendora`; optional `config-secrets` (Secret `sendora-secrets`) at `/run/secrets/sendora-config` |
| Startup probe | `GET /api/health`, every 5 s, timeout 3 s, up to 60 failures (5 minutes for start-up and migrations) |
| Readiness probe | `GET /api/health`, every 10 s, timeout 3 s |
| Liveness probe | `GET /api/health`, every 30 s, timeout 3 s, 3 failures |

`/api/health` answers `{"status":"ok"}` while the process serves HTTP. It reports **process health only**: not storage consistency, free capacity, SMTP delivery or the end-to-end HTTPS route. It stays available during a database import (maintenance mode). The Docker `HEALTHCHECK` in the image (`sendora healthcheck`) is ignored by Kubernetes; the probes replace it.

There is also a real readiness check, `GET /api/health/ready` (no authentication): `200` or `503` with checks for the database, the last audit write, free disk (256 MiB in `DATA_DIR`), backup age (newest backup at most 48 hours old while backups are on; tolerated in the first hour) and the audit chain. The manifest still uses `/api/health` for all probes; to use it, change the readiness probe:

```yaml
readinessProbe:
  httpGet:
    path: /api/health/ready
    port: http
  periodSeconds: 10
  timeoutSeconds: 3
```

Keep the liveness and startup probes on `/api/health`, so a full disk or an old backup takes the pod out of the Service instead of restarting it. Optional Prometheus metrics are served at `GET /api/metrics` when `SENDORA_METRICS_TOKEN_FILE` names a token file (mount it from a Secret like the other `_FILE` secrets); see [Configuration](Configuration).

---

## Image choice and pinning

- Use an image you trust and **pin it by version or digest**, never `latest`. All manifests use `ghcr.io/sendora-app/sendora:0.3.0`; the same image runs every flavour. This is the published release image (the full manifest says "pin a version or digest; see the releases on GitHub"); to use your own build, replace the `image:` line.
- Released images are built for `linux/amd64` and `linux/arm64` (see [Releases and images](#releases-and-images)).
- Since 0.1.5 release images are signed with cosign (keyless) and carry build-provenance and SBOM attestations. Verify the image and pin the verified digest; the commands are in the [Hardening guide](Hardening-Guide#44-verify-the-image-signature-provenance-and-sbom). An admission policy (Kyverno, Sigstore policy-controller) can enforce the signature.
- For a digest pin: `image: ghcr.io/sendora-app/sendora:0.3.0@sha256:<digest>`.

To build and push your own image:

```sh
IMAGE=registry.example.com/sendora:0.3.0
docker build --build-arg VERSION=0.3.0 -t "$IMAGE" .
docker push "$IMAGE"
```

Build for your nodes' CPU architecture (or a multi-platform image with `docker buildx`). A fork must point the footer's source link at its own source (`SENDORA_SOURCE_URL` or the `SOURCE_URL` build argument, see [Configuration](Configuration)). Configure `imagePullSecrets` for a private registry, and replace the `image:` line of the Deployment. What the image contains is described in [Docker Deployment](Docker-Deployment#the-image).

---

## Storage

### Choosing a StorageClass

The PVC uses the cluster default StorageClass because `storageClassName` is omitted. Set it explicitly when you need a specific class:

```yaml
spec:
  storageClassName: fast-ssd   # kubectl get storageclass
  accessModes:
    - ReadWriteOnce
```

Choose a class that supports **SQLite file locking and durable writes**:

| Storage type | Recommendation |
|---|---|
| Block storage (cloud disks, Ceph RBD, Longhorn, iSCSI, ...) | Recommended |
| Local storage (local PVs, local-path provisioners) | Recommended; the pod is bound to that node |
| hostPath | Tests only; see [below](#a-hostpath-persistentvolume-for-tests) |
| NFS and other network file systems | **Not recommended**; see [NFS caveats](#nfs-caveats) |

Confirm the PVC is `Bound` before troubleshooting startup:

```sh
kubectl -n sendora get pvc,pods
```

### PVC sizing

| Manifest | Requested size | Notes |
|---|---|---|
| Full | 100Gi | An example; size it for your files |
| Minimal | 2Gi | Enough for a first try; Sendora's storage quota is the real limit |

The volume holds the encrypted database and its WAL, every shared file (encrypted since 0.1.2), incomplete upload parts, database backups (`backups/`, seven automatic backups by default), branding and background images, and **temporary verified-download snapshots** (a ZIP or file copy made while a download is prepared). Leave headroom for those snapshots and for backups on top of the shared files. With an object store (0.2.0) the shared files live in the bucket and the volume only needs room for the database, backups and temporary transfer data; see [Storage backends](Storage-Backends#kubernetes-and-network). Review the CPU and memory limits for your file sizes and concurrency as well.

Many provisioners (hostPath, most NFS provisioners, many local-path provisioners) **do not enforce the requested size**. To really limit how much users can store, set the default storage quota under **Admin → Settings** (for example 2 GB), or in the ConfigMap as `SENDORA_DEFAULT_STORAGE_QUOTA_BYTES: "2000000000"` (bytes; default 10 GB; see [Configuration](Configuration)).

### No default StorageClass

When the cluster has no default class, the pod and the PVC stay `Pending` ("no storage class is set"). Fix it in one of three ways:

1. Add `storageClassName: <name>` under the PVC's `spec:` (find names with `kubectl get storageclass`).
2. Mark a class as default:
   `kubectl patch storageclass <name> -p '{"metadata":{"annotations":{"storageclass.kubernetes.io/is-default-class":"true"}}}'`
3. Create a matching PersistentVolume yourself, such as the hostPath volume below.

### A hostPath PersistentVolume for tests

For a test on a single node you can provide the volume yourself. `claimRef` pre-binds it to the `sendora-data` claim, so no other claim can take it:

```yaml
apiVersion: v1
kind: PersistentVolume
metadata:
  name: sendora-test-pv
spec:
  capacity:
    storage: 2Gi            # match the PVC request (100Gi for the full manifest)
  accessModes:
    - ReadWriteOnce
  persistentVolumeReclaimPolicy: Retain
  claimRef:
    namespace: sendora
    name: sendora-data
  hostPath:
    path: /mnt/data/sendora
    type: DirectoryOrCreate
  # Several nodes: pin the volume to the node that holds the data, so the pod
  # is always scheduled there.
  nodeAffinity:
    required:
      nodeSelectorTerms:
        - matchExpressions:
            - key: kubernetes.io/hostname
              operator: In
              values:
                - worker-1
```

Notes:

- hostPath volumes live on **one node** and are meant for tests. With several nodes, the `nodeAffinity` block is required so the pod always lands on the node with the data. Without it, a rescheduled pod would start on another node with an empty directory.
- If the cluster *does* have a default StorageClass, the PVC gets that class assigned and will not bind to a class-less PV. Then set the same `storageClassName` on both the PV and the PVC (for example `storageClassName: ""` on both, or a made-up name such as `manual`).
- `DirectoryOrCreate` creates the directory as `root`. Sendora runs as UID 10001 and needs to own it: either `chown 10001:10001` and `chmod 700` the directory on the node, or use the [ownership init container](#the-optional-init-container).
- **Talos Linux**: only `/var` is writable and `/var/mnt` is reserved for mounted disks. Use a path such as `/var/local/sendora` instead of `/mnt/data/sendora`.
- `Retain` keeps the data on the node when the PVC is deleted; the PV then becomes `Released` and must be cleaned up or re-bound by hand.
- A hostPath **PersistentVolume** used through a PVC is not checked by Pod Security admission, unlike a `hostPath` volume written directly into the pod spec. See [Pod Security levels](#pod-security-levels).

### NFS caveats

NFS works poorly with Sendora and is **not recommended**:

- **SQLite with WAL on network storage is not recommended.** SQLite relies on file locking and shared-memory coordination (`sendora.db-wal`, `sendora.db-shm`) that network file systems do not reliably provide. Corruption or locking errors are possible. Prefer block or local storage.
- **`root_squash` breaks the ownership init container.** With `root_squash` (the NFS default) the init container's root user is mapped to an unprivileged user, so `chown 10001:10001 /data` fails. The export must already be owned by UID 10001 on the NFS server.
- `fsGroup` is usually not applied to NFS volumes, so group-based access cannot replace ownership either.
- Most NFS provisioners do not enforce the PVC size; use Sendora's quota.

If you must use NFS anyway, have the storage administrator create the export directory owned by `10001:10001` with mode `0700`, and keep frequent full backups.

---

## Volume ownership (UID 10001)

The container runs without root as **UID/GID 10001** and drops all capabilities. At every start Sendora:

- creates the data root and `shares/`, `uploads/`, `backups/`, `branding/`, `backgrounds/` and changes them to mode **0700**;
- changes `sendora.db` and any `-wal`/`-shm` files to mode **0600**.

Changing a mode requires **ownership**. `fsGroup: 10001` can give group access when the storage driver supports it, but **is not enough by itself**: a root-owned volume root fails start-up with `chmod /data: operation not permitted`, even if it is group-writable. Do **not** use world-writable permissions.

Ways to arrange ownership, in order of preference:

1. **Storage provisioner or administrator**: provision the volume root (and any restored files) owned by `10001:10001`. This is what the full manifest expects and why it runs no root container.
2. **Fix it on the node** (hostPath and local volumes): `chown 10001:10001 <dir> && chmod 700 <dir>`.
3. **The optional init container** below.

Restored application files (database, share folders) must also be owned by UID 10001, not only the volume root: use `chown -R 10001:10001` on restore.

### The optional init container

The full manifest contains a commented-out init container for storage that cannot do this itself, such as hostPath or local-path on kind, minikube or k3s. Uncomment it there:

```yaml
initContainers:
  - name: volume-owner
    image: busybox:1.36.1
    command:
      - sh
      - -c
      - chown 10001:10001 /data && chmod 700 /data
    securityContext:
      runAsUser: 0
      runAsNonRoot: false
    volumeMounts:
      - name: data
        mountPath: /data
```

The minimal manifest always runs a tighter version of it, with privilege escalation disabled and only the two capabilities it needs:

```yaml
    securityContext:
      runAsUser: 0
      runAsNonRoot: false
      allowPrivilegeEscalation: false
      capabilities:
        drop:
          - ALL
        add:
          - CHOWN
          - FOWNER
```

Things to know:

- It changes only the volume root, not files inside it.
- It runs as **root**, so a namespace with Pod Security level `restricted` refuses the pod. See the next section.
- It does not work on NFS with `root_squash`.
- You can remove it again once the volume root is owned by UID 10001; the ownership persists on the volume.

---

## Pod Security levels

| Part | Meets level | Why |
|---|---|---|
| Main `sendora` container (both manifests) | **restricted** | non-root, `allowPrivilegeEscalation: false`, all capabilities dropped, `RuntimeDefault` seccomp, only PVC, Secret and `emptyDir` volumes |
| Full manifest without init container | **restricted** | as above, with `runAsNonRoot: true` at pod level |
| `volume-owner` init container (either manifest) | **baseline** (or privileged) | runs as root (`runAsNonRoot: false`); the minimal manifest's version adds `CHOWN` and `FOWNER`, which `baseline` allows and `restricted` does not |
| A `hostPath` volume written directly in the pod spec | **privileged** only | `baseline` refuses hostPath volumes in pods |
| A hostPath **PersistentVolume** used through a PVC | not checked | Pod Security only inspects the pod spec, which just names the PVC |

So:

- The full manifest creates the namespace with `restricted` **enforced**, so uncommenting the init container makes the pod be refused. Either arrange ownership through the storage (preferred), or lower the namespace to `baseline` for the first start and label it back afterwards.
- With the init container (or the minimal manifest), the namespace must allow at least `baseline`.
- If you need hostPath storage under `baseline`, use a hostPath PersistentVolume and a PVC, as in the [test volume example](#a-hostpath-persistentvolume-for-tests), not an inline `hostPath:` volume.

Example labels:

```sh
kubectl label namespace sendora pod-security.kubernetes.io/enforce=restricted   # full manifest, no init container
kubectl label namespace sendora pod-security.kubernetes.io/enforce=baseline     # with the init container
```

Other admission policies in your cluster (for example Kyverno or Gatekeeper rules) may impose their own restrictions on root containers, capabilities or hostPath.

---

## Database key and Secret

Sendora encrypts its database with SQLCipher using an external **32-byte key**. Since 0.3.0 a key encryption key derived from it also wraps the database's own versioned data keys: sensitive columns (user names, e-mail addresses, password hashes, share and file names, settings, audit details, ...) are encrypted per row, and share files are encrypted under the `files` data key. Data keys can be rotated online in **Admin → Keys**. One key file protects everything ([Encryption](Encryption), [ENCRYPTION.md](https://github.com/sendora-app/sendora/blob/main/docs/ENCRYPTION.md)). The key is never stored in the database or in backups.

### Generate the key once

Generate it **once**, on a trusted machine, outside the repository. It must be exactly **32 random raw bytes**: not hex, not base64, not a password, and no trailing newline. Either command refuses to overwrite an existing file:

```sh
# with OpenSSL
(umask 077; set -C; openssl rand 32 > ./database.key)
# or with Sendora's own tool (see Installation from Source)
sendora-db keygen -key-file ./database.key
```

On Windows use the PowerShell commands in [Create the database key and the Secret](#2-create-the-database-key-and-the-secret).

Store a copy in a password manager or other protected off-cluster storage **before you continue**:

- Losing the key makes the database, **all its backups** and the encrypted share files unreadable. It can never be regenerated.
- **Never generate a new key for an existing database.**
- For split custody, `sendora-db shamir-split -key-file ./database.key -threshold 3 -shares 5` prints Shamir shares; `sendora-db shamir-combine` rebuilds the file from enough of them.

### Create the Secret

Create the namespace and the Secret separately. **Do not put raw or base64 key material into the manifest or the repository.**

```sh
kubectl create namespace sendora
kubectl -n sendora create secret generic sendora-db-key \
  --from-file=database.key=./database.key
```

The key file must be readable by the operator running this command. Applying the full manifest later is fine: its Namespace resource matches the existing namespace.

### How the key reaches the process

- The Secret volume `database-key` projects the file with `defaultMode: 0440`, owned by root, at `/run/secrets/sendora/database.key` (read-only).
- `fsGroup: 10001` gives the non-root process group-read access, without group-write or world access.
- `SENDORA_DB_KEY_FILE` points to that path.

Sendora checks the key file at every start and refuses to start unless:

| Check | Error when it fails |
|---|---|
| `SENDORA_DB_KEY_FILE` is set | `SENDORA_DB_KEY_FILE is required` |
| The file can be opened | `database key file cannot be opened` |
| It is a regular file with no group-write and no world permissions (0400, 0440, 0600, 0640 are fine) | `database key must be a restricted regular file` |
| It is owned by root or by the user running Sendora | `database key file owner is not trusted` |
| It contains exactly 32 bytes | `database key file must contain exactly 32 raw bytes` |

### Protect it

Restrict who can read Secrets in the namespace, enable **encryption at rest** for cluster Secrets, and keep a separate off-cluster key backup. A Kubernetes Secret is not a backup.

---

## Settings with the ConfigMap

Every setting from **Admin → Settings** can be set in the `sendora-config` ConfigMap as `SENDORA_<SETTING>` (the setting key in capitals). The full list is on [Configuration](Configuration). The Deployment loads all entries with `envFrom`.

```yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: sendora-config
  namespace: sendora
data:
  SENDORA_ALLOW_SELF_REGISTRATION: "false"
  SENDORA_IDLE_LOGOUT_MINUTES: "60"
  SENDORA_SMTP_HOST: smtp.example.com
  SENDORA_SMTP_PORT: "587"
  SENDORA_SMTP_TLS: starttls
  SENDORA_SMTP_USER: sendora@example.com
  SENDORA_SMTP_FROM: Sendora <sendora@example.com>
  SENDORA_TRUSTED_PROXIES: 10.0.0.0/8   # your Ingress controller's pod network
```

How configured values behave:

- They are validated with the same rules as the admin screen and **written to the database at every start**: the configuration always wins.
- They are shown **read-only** in Admin → Settings.
- An invalid value **stops the pod** with an error naming the variable, for example `configuration: SENDORA_SMTP_PORT: ...`. Check `kubectl -n sendora logs deploy/sendora`.
- Removing a variable makes the setting editable in the screen again; it keeps its last value.
- Quote numbers and booleans (`"60"`, `"false"`): ConfigMap values must be strings.

ConfigMap changes are **not** picked up by a running pod. Apply and restart:

```sh
kubectl apply -f deploy/kubernetes.yaml
kubectl -n sendora rollout restart deployment/sendora
```

Variables that are not admin settings (`SENDORA_FLAVOUR`, `APP_URL`, `HOST`, `PORT`, `DATA_DIR`, `SENDORA_DB_KEY_FILE`, `SENDORA_DB_INITIALIZE`, `SENDORA_TRUSTED_PROXIES`, `SENDORA_SETUP_CODE`, `JWT_SECRET`, `TZ`, ...) can live in either the ConfigMap or the Deployment's `env:` list. See [Configuration](Configuration) for all of them.

---

## Secret files for SMTP and login providers

Keep passwords and client secrets out of the ConfigMap. Put them in a Secret, mount it as files and point to them with the `_FILE` form of the variable.

1. Create the Secret **first**:

   ```sh
   kubectl -n sendora create secret generic sendora-secrets \
     --from-file=smtp-password=./smtp-password \
     --from-file=entra-client-secret=./entra-client-secret
   ```

2. Uncomment in the Deployment the `config-secrets` volume:

   ```yaml
   - name: config-secrets
     secret:
       secretName: sendora-secrets
       defaultMode: 0440
   ```

3. Uncomment its volume mount:

   ```yaml
   - name: config-secrets
     mountPath: /run/secrets/sendora-config
     readOnly: true
   ```

4. Uncomment the variables:

   ```yaml
   - name: SENDORA_SMTP_PASSWORD_FILE
     value: /run/secrets/sendora-config/smtp-password
   - name: SENDORA_PROVIDER_ENTRA_CLIENT_SECRET_FILE
     value: /run/secrets/sendora-config/entra-client-secret
   ```

Rules for `_FILE` variables:

- Any setting variable accepts the `_FILE` suffix; the file holds the value.
- Trailing line breaks in the file are removed, so files written with `echo` work.
- The file may be at most 64 KiB.
- A variable that points to a **missing or unreadable file stops the pod** (`configuration: SENDORA_..._FILE: ...`). Create the Secret before you add the variable.

---

## First start

The checked-in full manifest defaults to `SENDORA_DB_INITIALIZE: "false"` and **will not create a missing database** until you explicitly opt in. That protects you from a lost volume being silently replaced by an empty database.

1. Review the manifest: image, PVC size and class, resources, `APP_URL`, ConfigMap.
2. Make sure the volume will be owned by UID 10001 (see [Volume ownership](#volume-ownership-uid-10001)).
3. Create the [database key Secret](#database-key-and-secret) (and `sendora-secrets` if you use it).
4. For a **new PVC/database only**, temporarily set `SENDORA_DB_INITIALIZE` to `"true"` in the Deployment, while access is still private.
5. Apply and watch:

   ```sh
   kubectl apply -f deploy/kubernetes.yaml
   kubectl -n sendora get pvc,pods,services
   kubectl -n sendora logs deployment/sendora
   ```

6. Read the one-time setup code from the log:

   ```sh
   kubectl -n sendora logs deploy/sendora | grep "setup code"
   ```

   The line reads `first-run setup code: XXXX-XXXX-XXXX (enter it on the setup page; it changes on every restart until setup is done)`. It is printed only while the database contains no users. Instead of the generated code you can set your own with `SENDORA_SETUP_CODE` (at least 16 characters; shorter values, one repeated character or a sequential run are ignored and a random code is used, with a log line).
7. Complete setup privately (see [Bootstrap through a port-forward](#bootstrap-through-a-port-forward)) and create the administrator account.
8. Set `SENDORA_DB_INITIALIZE` back to `"false"` and reapply. Keep it `false` for upgrades, restored databases and every later start.

`SENDORA_DB_INITIALIZE=true` only permits creating a **new** encrypted database (in 0.3 with per-column encryption from its first start). It never converts, overwrites or imports an existing database; a database created by 0.2 is converted with `sendora-db upgrade-encryption` ([Upgrading to 0.3.0](#upgrading-to-030)). An existing plaintext (unencrypted) database requires the offline migration described on [Installation from Source](Installation-From-Source#migrating-a-plaintext-database-to-sqlcipher).

---

## Access: port-forward or Ingress with HTTPS

### APP_URL

`APP_URL` is the canonical public address. The full manifest sets **`https://sendora.example.com`**; replace it with your real HTTPS origin. It overrides the administrator setting `application_url` and is used for:

- links in emails and on screen;
- OAuth/OIDC callback URLs;
- origin checks (unsafe cross-origin requests are rejected);
- secure cookies (an `https://` URL makes cookies `Secure`).

### Bootstrap through a port-forward

A plain HTTP port-forward does not match the full manifest's HTTPS origin and secure cookies, so sign-in fails. For a temporary bootstrap:

1. Temporarily set `APP_URL=http://localhost:8080`.
2. Forward the Service:

   ```sh
   kubectl -n sendora port-forward service/sendora 8080:80
   ```

3. Open http://localhost:8080 and complete setup.
4. **Restore the real HTTPS `APP_URL`** before external access, email or OAuth configuration.

Do not leave both configurations active, and never expose bootstrap access publicly. Alternatively, finish setup through the Ingress at the real HTTPS origin while access to it is still restricted.

### Ingress with TLS

1. Install and configure an Ingress controller and note its `ingressClassName`.
2. Point your hostname's DNS to the controller's endpoint.
3. Provision a TLS Secret named **`sendora-tls`** in the `sendora` namespace with a certificate valid for your hostname. The manifest does not create certificates and does not assume a certificate manager (with cert-manager, an annotation on the Ingress can create it).
4. Uncomment the final Ingress block **only after private first-run setup**, replacing the `nginx` class and the `sendora.example.com` hostname:

   ```yaml
   apiVersion: networking.k8s.io/v1
   kind: Ingress
   metadata:
     name: sendora
     namespace: sendora
   spec:
     ingressClassName: nginx # Replace with your installed controller's class.
     tls:
       - hosts:
           - sendora.example.com
         secretName: sendora-tls
     rules:
       - host: sendora.example.com
         http:
           paths:
             - path: /
               pathType: Prefix
               backend:
                 service:
                   name: sendora
                   port:
                     name: http
   ```

5. Keep the Ingress host, the TLS hosts and `APP_URL` **identical**.
6. Set [`SENDORA_TRUSTED_PROXIES`](#trusted-proxies).
7. Enforce HTTPS redirects in the controller.

The backend stays plain HTTP on port 8080 inside the cluster; HTTPS terminates at the trusted Ingress. Keep the Service `ClusterIP` so nothing bypasses the Ingress.

### Upload size and timeouts

The controller must allow Sendora's transfer pattern. Its defaults are often too small:

| Requirement | Why | Typical value |
|---|---|---|
| Request body size at least 64 MiB | Browsers upload in 8 MiB chunks; the API accepts up to 64 MiB per chunk | `100m` |
| `PATCH` allowed | Upload chunks are sent with `PATCH /api/uploads/{id}/files/{idx}` | |
| Long read/send timeouts | Download preparation (ZIP, verified snapshots) can take a while; large downloads run for a long time | 10 minutes or more |
| No request buffering | Chunks should stream to Sendora rather than be spooled to the controller's disk | off |
| No response buffering or compression of downloads | Downloads must arrive with their exact size and checksum; transformation breaks verification | off |

Sendora itself aborts a download when the client stops reading for 60 seconds.

Settings are controller-specific and not portable, so the manifest has no annotations. As an **example for the ingress-nginx controller**:

```yaml
metadata:
  annotations:
    nginx.ingress.kubernetes.io/proxy-body-size: "100m"
    nginx.ingress.kubernetes.io/proxy-read-timeout: "600"
    nginx.ingress.kubernetes.io/proxy-send-timeout: "600"
    nginx.ingress.kubernetes.io/proxy-request-buffering: "off"
    nginx.ingress.kubernetes.io/proxy-buffering: "off"
    nginx.ingress.kubernetes.io/ssl-redirect: "true"
```

Other controllers (Traefik, HAProxy, cloud load balancers, Gateway API implementations) have equivalent options; check their documentation. The [Docker Deployment](Docker-Deployment#running-behind-an-https-reverse-proxy) page shows the same limits for Caddy and nginx.

### Trusted proxies

Behind an Ingress, set `SENDORA_TRUSTED_PROXIES` to the address range of the Ingress controller pods (for example your pod network CIDR):

```yaml
  SENDORA_TRUSTED_PROXIES: 10.0.0.0/8
```

- The value is a comma- or space-separated list of IP addresses and CIDR ranges. An invalid entry stops the pod.
- Only requests whose TCP peer is in this list may set `X-Forwarded-For` and `X-Forwarded-Proto`. Sendora uses the right-most address in `X-Forwarded-For` that is not itself a trusted proxy.
- **Without it**, every visitor appears to come from the controller's address. Rate limits and the automatic address blocking then treat all users as one: one attacker could block everybody.
- Also with it, the controller must itself see the real client address. With a `LoadBalancer`/`NodePort` Service in front of the controller, that usually requires `externalTrafficPolicy: Local` or the PROXY protocol on the controller.

---

## Microsoft Entra ID from the ConfigMap

Add the provider to the ConfigMap; its client secret comes from `sendora-secrets` (see [Secret files](#secret-files-for-smtp-and-login-providers)):

```yaml
  SENDORA_PROVIDER_ENTRA_TYPE: entra
  SENDORA_PROVIDER_ENTRA_NAME: Company login
  SENDORA_PROVIDER_ENTRA_TENANT_ID: 00000000-0000-0000-0000-000000000000
  SENDORA_PROVIDER_ENTRA_CLIENT_ID: 00000000-0000-0000-0000-000000000000
  SENDORA_PROVIDER_ENTRA_ALLOW_REGISTRATION: "true"
```

and in the Deployment:

```yaml
  - name: SENDORA_PROVIDER_ENTRA_CLIENT_SECRET_FILE
    value: /run/secrets/sendora-config/entra-client-secret
```

In the Entra app registration:

- Register the callback `https://<your host>/api/auth/oidc/config-entra/callback` as a **Web** redirect URI. The `entra` part is the lower-cased `<ID>` from the variable names (`SENDORA_PROVIDER_<ID>_...`).
- Use the **Application (client) ID** and the **Directory (tenant) ID** from the app's Overview page, not the Object ID.

Once accounts are linked to a configured provider, its type, client ID and issuer cannot change; use a new `<ID>` instead. All provider fields are on [Configuration](Configuration); the Entra setup itself is on [Accounts and Authentication](Accounts-and-Authentication).

---

## Upgrades and rollbacks

### Upgrade

1. Read the [changelog](https://github.com/sendora-app/sendora/blob/main/CHANGELOG.md).
2. Make a **verified backup** (Admin → Backups, or an offline full backup as in [Backups and restore](#backups-and-restore)) and confirm you still have the database key.
3. Change the image to the new version (pin a version or digest, not `latest`) and apply.
   With `Recreate`, the old pod stops before the new one starts. Database migrations run at start.
4. Watch the start:

   ```sh
   kubectl -n sendora rollout status deployment/sendora
   kubectl -n sendora logs deploy/sendora
   ```

Keep `SENDORA_DB_INITIALIZE` at `"false"` during upgrades. Expect a short downtime: `Recreate` is not high availability.

#### Upgrading to 0.3.0

Read the 0.3.0 upgrade notes in the [changelog](https://github.com/sendora-app/sendora/blob/main/CHANGELOG.md) and [Upgrading from 0.2 to 0.3](https://github.com/sendora-app/sendora/blob/main/docs/CHOOSING-A-FLAVOUR.md#upgrading-from-02-to-03). Without `SENDORA_FLAVOUR`, 0.3 starts in the mode 0.2 used. In short:

1. Make a full offline backup of the volume and keep the key ([Full offline backup](#full-offline-backup)).
2. With Sendora scaled to zero, convert the database to per-column encryption in a [maintenance pod](#offline-maintenance-with-sendora-db). A 0.2 database is refused at start until this is done. The tool first writes a safety copy next to the database (`<database>.pre-column-encryption-<timestamp>`):

   ```sh
   # single-tenant
   sendora-db upgrade-encryption -source /data/sendora.db -data-dir /data
   # multi-tenant: the platform database once, then every tenant in /data/tenants
   sendora-db upgrade-encryption -platform -data-dir /data
   sendora-db upgrade-encryption -source /data/tenants/<id>/sendora.db -data-dir /data/tenants/<id> -tenant <id>
   ```

   `-key-file` defaults to `SENDORA_DB_KEY_FILE`. A tenant imported from a single-tenant installation that still uses that installation's key needs `-legacy-root` (see the upgrade notes).
3. Set the image to `ghcr.io/sendora-app/sendora:0.3.0` and scale back to one replica.
4. Convert the share files written by 0.2: until then they are refused with HTTP 503 (`verify-files` reports them as `legacy-key`). Use **Admin → Keys → Convert legacy files** (step-up required, `POST /api/admin/keys/reencrypt-files`), or offline `sendora-db files-reencrypt -source /data/sendora.db -data-dir /data` (for a tenant: `-source /data/tenants/<id>/sendora.db -data-dir /data/tenants/<id> -tenant <id>`) in the maintenance pod.
5. Check the installation, then delete the safety copies.

The audit chain written by 0.2 is not converted and reports as broken from its first record under the new `audit-mac` key; the records themselves stay. Backups made before the upgrade are 0.2 databases and need the same conversion after a restore. NetworkPolicies are no longer part of the manifests ([NetworkPolicies](#networkpolicies)); policies created by an earlier manifest stay until you delete them. The license is now AGPL-3.0-or-later.

**Upgrading to 0.1.5:** everyone must sign in again once. New defaults apply only to new installations (an upgraded instance keeps its `mfa_policy` and starts with password maximum age 0). Remove `SENDORA_LOGGING_ENABLED` and `SENDORA_LOG_RETENTION_HOURS` from the ConfigMap (they are ignored; the audit log is always on, see [Audit log](Audit-Log)). When you re-apply the current full manifest, it adds the `restricted` Pod Security labels and the ServiceAccount (the NetworkPolicies are in `deploy/networkpolicy.yaml` since 0.3.0): remove a root init container. Any `*_FILE` secret must now be mode `0440`/`0400` (the Secret `defaultMode: 0440` in the examples is fine).

### Rollback

Going back to an older image after an upgrade is **not supported** once new columns or tables exist. `kubectl rollout undo` alone is therefore not a rollback. Instead:

1. Scale to zero: `kubectl -n sendora scale deployment/sendora --replicas=0` and wait until the pod is gone.
2. Restore the backup taken **before** the upgrade (database and matching files), owned by UID 10001. A 0.2 database converted by `sendora-db upgrade-encryption` and share files converted by files-reencrypt cannot be read by 0.2 again.
3. Set the old image and scale back to one replica.

More on version-specific notes: [Upgrades and Backups](Upgrades-and-Backups).

---

## Backups and restore

### What is in a backup

| Backup kind | Contains | Does not contain |
|---|---|---|
| Admin → Backups (manual and automatic) | the encrypted database only, stored in `/data/backups/` | shared files, upload parts, branding/background images, the key |
| Full offline backup of the volume | everything in `/data` | the key, the manifest, Secrets |

Keep **full, protected backups outside the PVC**, together with the deployment configuration and the external Secrets (database key, SMTP and provider secrets). Built-in backups live on the same volume and are lost with it.

### Full offline backup

1. Scale the Deployment to zero and **confirm the pod and process have stopped**:

   ```sh
   kubectl -n sendora scale deployment/sendora --replicas=0
   kubectl -n sendora get pods        # wait until no sendora pod is left
   ```

2. Mount the volume in a helper pod (or on the node, for local storage) and copy the **entire** `/data` tree, including `sendora.db-wal` and `sendora.db-shm` if present, preserving ownership and permissions. Do not copy only `sendora.db`: committed changes may still be in the WAL.
3. Scale back to exactly one replica:

   ```sh
   kubectl -n sendora scale deployment/sendora --replicas=1
   ```

### Restore

1. Scale to zero and confirm the pod has stopped.
2. Copy the backup onto the volume, with **UID 10001 ownership** (`chown -R 10001:10001`).
3. Keep `SENDORA_DB_INITIALIZE` at `"false"` and use the **same database key** Secret.
4. Start exactly one instance and verify accounts, old single-file and ZIP downloads, branding and settings.

Test a full restore before relying on the deployment.

### Moving data onto the PVC

Stored file locations are resolved against the server's own `DATA_DIR/shares/<share id>/` using only the base name of each recorded file. A database and share folders moved to the PVC at `/data` therefore keep working, as long as each share folder is copied over intact. Keep an untouched full backup and verify old downloads after the move. Neither the manifest nor changing `DATA_DIR` copies any data.

### Do not delete the PVC casually

Whether data survives deleting the claim (or the namespace) depends on the StorageClass/PV **reclaim policy** (`Delete` removes the data).

---

## Offline maintenance with sendora-db

The image contains the offline tool `sendora-db` (`/usr/local/bin/sendora-db`) for verified backups, verification, plaintext migration, MFA resets and, since 0.3.0, the encryption upgrade, offline key rotation (`rotate-key`, `retire-key`), `files-reencrypt` and Shamir key shares ([offline commands](https://github.com/sendora-app/sendora/blob/main/docs/ENCRYPTION.md#offline-commands)); all commands are described on [Installation from Source](Installation-From-Source#the-offline-tool-sendora-db). Run it **only while Sendora is scaled to zero**, in a one-off pod that mounts the same PVC and key. Example:

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: sendora-maintenance
  namespace: sendora
spec:
  restartPolicy: Never
  automountServiceAccountToken: false
  securityContext:
    runAsNonRoot: true
    runAsUser: 10001
    runAsGroup: 10001
    fsGroup: 10001
    seccompProfile:
      type: RuntimeDefault
  containers:
    - name: sendora-db
      image: ghcr.io/sendora-app/sendora:0.3.0   # same image as the Deployment
      command:
        - sendora-db
        - verify
        - -source
        - /data/sendora.db
      env:
        - name: SENDORA_DB_KEY_FILE
          value: /run/secrets/sendora/database.key
      securityContext:
        allowPrivilegeEscalation: false
        capabilities:
          drop:
            - ALL
      volumeMounts:
        - name: data
          mountPath: /data
        - name: database-key
          mountPath: /run/secrets/sendora
          readOnly: true
  volumes:
    - name: data
      persistentVolumeClaim:
        claimName: sendora-data
    - name: database-key
      secret:
        secretName: sendora-db-key
        defaultMode: 0440
```

```sh
kubectl -n sendora scale deployment/sendora --replicas=0
kubectl apply -f sendora-maintenance.yaml
kubectl -n sendora logs pod/sendora-maintenance
kubectl -n sendora delete pod sendora-maintenance
kubectl -n sendora scale deployment/sendora --replicas=1
```

Replace the `command` list for other tasks. A locked-out administrator, for example, is recovered with `sendora-db mfa-reset -source /data/sendora.db -user admin`.

The same pod can check the audit chain (`sendora-db audit-verify -source /data/sendora.db`, add `-json` for machine output) and every stored share file (`sendora-db verify-files -source /data/sendora.db -data-dir /data`); both exit non-zero on a problem. `sendora-db upgrade-encryption`, `rotate-key`, `retire-key` and `files-reencrypt` write a safety copy or rewrite files on the volume; take a full backup first. The pod meets the `restricted` Pod Security level and needs no network, so a default-deny NetworkPolicy does not affect it.

---

## Multi-tenant deployment

In the **multi** flavour one Sendora pod serves many organisations ([Multi-tenant](Multi-Tenant)). The manifest selects it with `SENDORA_MULTI_TENANT: "true"`, which 0.3 keeps as an alias of `SENDORA_FLAVOUR=multi`. The example [`deploy/kubernetes-multi-tenant.yaml`](https://github.com/sendora-app/sendora/blob/main/deploy/kubernetes-multi-tenant.yaml) shows the pieces; replace `sendora.example.com` everywhere.

| Object | Name | Notes |
|---|---|---|
| ConfigMap | `sendora-config` | `SENDORA_MULTI_TENANT: "true"`, `SENDORA_BASE_DOMAIN`, `SENDORA_TRUSTED_PROXIES` (the ingress controller's pod network, also for `X-Forwarded-Host`), platform settings, platform SMTP, and commented `SENDORA_PLATFORM_STORAGE_*` and `SENDORA_PLATFORM_MFA_REQUIRED` |
| PersistentVolumeClaim | `sendora-data` | 100Gi, `ReadWriteOnce`: `platform.db` plus `tenants/<id>/` for every tenant |
| Deployment | `sendora` | **One replica**, `Recreate`, the same hardened security context as the single-tenant manifest; master key from the `sendora-db-key` Secret; `SENDORA_DB_INITIALIZE: "false"` (set `"true"` for the very first start only, to create `platform.db`) |
| Service | `sendora` | ClusterIP, port 80 → 8080 |
| Certificate | `sendora-wildcard` | cert-manager, `sendora.example.com` and `*.sendora.example.com`, DNS-01 `ClusterIssuer` |
| Ingress | `sendora` | Host `*.sendora.example.com` with the wildcard TLS secret; add a host and certificate per custom domain (HTTP-01 works for those) |
| NetworkPolicy (separate file, not applied by the manifest) | `default-deny`, `sendora` | In [`deploy/networkpolicy-multi-tenant.yaml`](https://github.com/sendora-app/sendora/blob/main/deploy/networkpolicy-multi-tenant.yaml), recommended when your CNI enforces NetworkPolicy: deny everything, then allow ingress on 8080 from the ingress controller's namespace (**placeholder** `ingress-controller-namespace`: replace it) and egress to cluster DNS, TCP 443 (sign-in providers, webhooks, object storage) and SMTP 587/465, never to link-local addresses. Restricting egress matters more here, because tenant administrators choose SMTP, sign-in and webhook targets |

```sh
kubectl create namespace sendora
kubectl -n sendora create secret generic sendora-db-key --from-file=database.key=./database.key
kubectl -n sendora create secret generic sendora-platform-smtp --from-literal=password='...'
kubectl apply -f deploy/kubernetes-multi-tenant.yaml       # first start: SENDORA_DB_INITIALIZE "true"
# recommended if your CNI enforces NetworkPolicy (replace the ingress-controller namespace placeholder first):
kubectl apply -f deploy/networkpolicy-multi-tenant.yaml
kubectl -n sendora logs deploy/sendora | grep "platform console setup code"
# open https://admin.sendora.example.com and create the first platform administrator
```

| Point | What to know |
|---|---|
| DNS | A wildcard record `*.sendora.example.com` to the ingress controller (covers `admin.`); custom domains need their own record plus the TXT verification record. |
| Master key | Encrypts nothing directly; every tenant's database key is derived from it, and from that each tenant's key encryption key for its column, file and audit keys. Losing it loses all tenants: keep a protected recovery copy. |
| Key management | Tenant administrators rotate their own keys in **Admin → Keys**. The platform console's **Key management** tab shows each tenant's key status and lets a platform administrator force a rotation for one or all tenants (step-up, written reason, audited, limited by `SENDORA_KEY_OPS_PER_HOUR`, default 10); it never shows key material. |
| Wider egress | Organisations choose their own storage and mail servers: a store on another port (for example MinIO on 9000), syslog on 6514 or SMTP on 25 needs an extra egress rule. Wider egress does not open the platform's network to tenants: the SSRF guard still refuses private, loopback, link-local, CGNAT and metadata targets that a tenant configures, unless the platform allows private targets for that tenant. |
| Restart | *Restart now* in the console re-executes the process inside the pod (`SENDORA_RESTART_MODE=exec`, default). With `exit` the container exits with code 75 and Kubernetes restarts it. |
| Converting an existing deployment | Use Admin → Multi-tenant in the running single-tenant pod, then switch the Ingress to the wildcard host and certificate before restarting; or run `sendora-db tenant-import` in a one-off pod with the server scaled to 0 ([offline maintenance](#offline-maintenance-with-sendora-db)). |
| Offline commands | `sendora-db platform-admin-reset`, `tenant-import`, `upgrade-encryption -platform -data-dir /data`, and `upgrade-encryption`/`files-reencrypt`/`verify`/`verify-files`/`audit-verify` with `-tenant <id>` run in the same kind of one-off pod as the other offline commands. |

---

## Helm chart

The chart in [`deploy/helm/sendora`](https://github.com/sendora-app/sendora/tree/main/deploy/helm/sendora) installs Sendora in any of the three flavours (`flavour: single | multi | cluster`). It installs the **application only**: PostgreSQL, certificates, DNS, the ingress controller and storage classes stay with you. Its pods meet the `restricted` Pod Security Standard; it supports secret references (`existingSecret`), a values schema, an optional Ingress, PodDisruptionBudgets and the master key as a directory of `master-<n>` versions. A NetworkPolicy is rendered only with `networkPolicy.enabled: true` (off by default, for the same CNI reason as above).

```sh
helm install sendora deploy/helm/sendora -n sendora --create-namespace -f my-values.yaml
```

Start from `values-single-example.yaml`, `values-multi-example.yaml` or `values-cluster-example.yaml` in the chart directory. For single and multi, set `database.initialize: false` after the first start. Values, master key handling, upgrades and backups are described in [docs/helm.md](https://github.com/sendora-app/sendora/blob/main/docs/helm.md); the Cluster flavour's prerequisites (PostgreSQL 18 on CloudNativePG, PgBouncer, the key endpoint) are in the [Cluster quickstart](https://github.com/sendora-app/sendora/blob/main/docs/cluster/QUICKSTART.md).

---

## Single instance rules

These rules apply to the single and multi flavours (the manifests on this page and the chart's `single`/`multi` modes).

- **Never increase `replicas`**, and never run another Deployment, Job or pod against this data volume while Sendora is running.
- `Recreate` prevents overlap during ordinary Deployment updates. It is not high availability and does not protect against another workload using the same PVC.
- `ReadWriteOnce` restricts mounting to one **node**, not necessarily to one pod: several pods on the same node can still mount it.
- Do not force-delete a pod or start its replacement while the original process might still be running (for example on an unreachable node).
- Updates and failures cause downtime. Plan for it.
- A database import from Admin → Backups restarts the process inside the same container (it re-executes itself); the pod is not replaced.

---

## Troubleshooting

Start with:

```sh
kubectl -n sendora get pvc,pods,events
kubectl -n sendora describe pod -l app=sendora
kubectl -n sendora logs deploy/sendora
kubectl -n sendora logs deploy/sendora -c volume-owner   # if you use the init container
```

| Symptom | Likely cause and fix |
|---|---|
| Pod and PVC stay `Pending`: "no storage class is set" | The cluster has no default StorageClass. Set `storageClassName` on the PVC, mark a class as default, or create a matching PersistentVolume ([No default StorageClass](#no-default-storageclass)). |
| PVC stays `Pending` although a hostPath PV exists | Size, access mode or `storageClassName` of PV and PVC do not match, or the cluster's default class was assigned to the PVC. Set the same class on both. |
| Pod `Pending`, "volume node affinity conflict" | The PV is pinned to a node the pod cannot run on (node down, taints). |
| `chmod /data: operation not permitted` or other permission errors on `/data` | The volume root is not owned by UID 10001. Let the storage administrator fix ownership, or on local clusters (kind, minikube, k3s with local-path) use the `volume-owner` init container ([Volume ownership](#volume-ownership-uid-10001)). |
| Init container fails with `chown: ... Operation not permitted` | NFS with `root_squash`. Pre-create the export owned by `10001:10001` on the NFS server ([NFS caveats](#nfs-caveats)). |
| Pod is refused: "violates PodSecurity restricted" | The root init container (or an inline hostPath volume) is not allowed at `restricted`. Remove it and fix ownership through storage, or label the namespace `baseline` ([Pod Security levels](#pod-security-levels)). |
| Pod is refused: "violates PodSecurity baseline: hostPath volumes" | An inline `hostPath:` volume in the pod spec. Use a hostPath PersistentVolume with a PVC instead. |
| `SENDORA_DB_KEY_FILE is required` / `database key file cannot be opened` | The variable is missing, or the `sendora-db-key` Secret or its `database.key` item is missing or not mounted. |
| `database key must be a restricted regular file` | The key file has group-write or world permissions. Mount the Secret with `defaultMode: 0440` (readable through `fsGroup: 10001`). |
| `database key file owner is not trusted` | The key file is owned neither by root nor by UID 10001 (for example a hostPath key file). |
| `database key file must contain exactly 32 raw bytes` | The Secret holds hex, base64 text, a password or a trailing newline. Create it from the raw 32-byte file with `--from-file`. |
| `database missing; explicit initialization required` | New, empty volume (or the wrong volume or `DATA_DIR`). For a genuinely new installation set `SENDORA_DB_INITIALIZE: "true"` once ([First start](#first-start)). If you expected existing data, check the PVC instead. |
| `database cannot be read with supplied key` | Wrong key for this database. Use the original key; never generate a new one for existing data. |
| `the database holds plaintext in columns that must be encrypted ...; run: sendora-db upgrade-encryption` | A database created by 0.2. Convert it offline ([Upgrading to 0.3.0](#upgrading-to-030)); for the multi-tenant platform database the message names `sendora-db upgrade-encryption -platform -data-dir ...`. |
| Downloads of older files fail with HTTP 503 after the upgrade | Share files written by 0.2 are not yet converted. Run **Admin → Keys → Convert legacy files** or `sendora-db files-reencrypt`. |
| `plaintext database requires offline SQLCipher migration` | An old unencrypted database. Migrate it offline ([Installation from Source](Installation-From-Source#migrating-a-plaintext-database-to-sqlcipher)). |
| `required SQLCipher 4.20.0 engine unavailable` | A self-built image without the exact SQLCipher 4.20.0 engine. Build from the project's Dockerfile. With 0.1.3 or older this message could also mean a wrong key (since 0.1.4 that is reported as `database cannot be read with supplied key`). |
| `configuration: SENDORA_...: ...` | A ConfigMap value is invalid, or a `_FILE` variable points to a missing file. The message names the variable. |
| `invalid trusted proxy "..."` | `SENDORA_TRUSTED_PROXIES` contains something that is not an IP address or CIDR range. |
| `JWT_SECRET must be at least 32 characters` | A short `JWT_SECRET` is set. Remove it (a secret is generated) or use 32+ characters. |
| Setup page asks for a code | Read it from the log: `kubectl -n sendora logs deploy/sendora \| grep "setup code"`. It changes on every restart until setup is done. |
| Sign-in fails after setup through a port-forward | `APP_URL` is HTTPS but you use `http://localhost`. Temporarily set `APP_URL=http://localhost:8080` ([Bootstrap](#bootstrap-through-a-port-forward)). |
| Sign-in, links or OAuth callbacks use the wrong host | `APP_URL` does not match the public HTTPS address. |
| Everyone gets blocked or rate limited together | `SENDORA_TRUSTED_PROXIES` is not set behind the Ingress, or the controller itself does not see client addresses. |
| Uploads fail with HTTP 413 | The Ingress body size limit is below the chunk size. Raise it to at least 64 MiB ([Upload size and timeouts](#upload-size-and-timeouts)). |
| Large downloads or ZIP preparation break off | Ingress read/send timeouts too short, or response buffering enabled. |
| Pod restarts during start-up of a large database | The startup probe allows 5 minutes. Raise `failureThreshold` if migrations take longer. |
| Pod is `OOMKilled` | Raise the memory limit (example: 1Gi). |
| `/tmp` full or the pod is evicted for ephemeral storage | Raise the `tmp` `emptyDir` `sizeLimit` (example: 1Gi). |
| ConfigMap change has no effect | Running pods do not reload it: `kubectl -n sendora rollout restart deployment/sendora`. |
| `ImagePullBackOff` | Tag does not exist, wrong architecture, or the ghcr.io package is private and no `imagePullSecret` is set. |

More general problems: [Troubleshooting](Troubleshooting).

---

## Releases and images

Pushing a version tag (for example `v0.3.0`) to the GitHub repository runs the release workflow ([`.github/workflows/release.yml`](https://github.com/sendora-app/sendora/blob/main/.github/workflows/release.yml)). It:

- runs the full test suite for that tag first, then builds the image natively for `linux/amd64` and `linux/arm64` (no emulation);
- publishes it to the GitHub Container Registry as `ghcr.io/sendora-app/sendora:0.3.0`, `:0.3` and `:latest` (only a newly pushed tag moves `latest`; a manual rebuild of an old version does not);
- signs it keylessly with cosign and publishes GitHub build-provenance and SBOM (SPDX) attestations (since 0.1.5; earlier images are unsigned). A manual release never overwrites a published version.

A new package on ghcr.io is **private** until its visibility is set to public in the package settings on GitHub. For a private package, create an `imagePullSecret` with a token that has `read:packages`:

```sh
kubectl -n sendora create secret docker-registry ghcr-pull \
  --docker-server=ghcr.io --docker-username=<user> --docker-password=<token>
```

and reference it under the pod spec:

```yaml
imagePullSecrets:
  - name: ghcr-pull
```

---

**See also:** [Docker Deployment](Docker-Deployment) · [Configuration](Configuration) · [Upgrades and Backups](Upgrades-and-Backups) · [Security Notes](Security-Notes) · [Hardening Guide](Hardening-Guide) · [Troubleshooting](Troubleshooting)
