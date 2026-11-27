Plain manifests for a first try and for production, and a Helm chart for all three flavours.

| File | Use |
|---|---|
| [`deploy/kubernetes-minimal.yaml`](https://github.com/sendora-app/sendora/blob/main/deploy/kubernetes-minimal.yaml) | First try: volume, one pod, service, port-forward |
| [`deploy/kubernetes.yaml`](https://github.com/sendora-app/sendora/blob/main/deploy/kubernetes.yaml) | Production starting point: namespace with Pod Security "restricted", own ServiceAccount without token, ConfigMap, Secrets, read-only non-root pod, probes |
| [`deploy/networkpolicy.yaml`](https://github.com/sendora-app/sendora/blob/main/deploy/networkpolicy.yaml) | Recommended default-deny NetworkPolicies for `kubernetes.yaml`, plus a commented Ingress example. **Not applied by the manifest**: apply it yourself when your CNI enforces NetworkPolicy |
| [`deploy/kubernetes-multi-tenant.yaml`](https://github.com/sendora-app/sendora/blob/main/deploy/kubernetes-multi-tenant.yaml), [`deploy/networkpolicy-multi-tenant.yaml`](https://github.com/sendora-app/sendora/blob/main/deploy/networkpolicy-multi-tenant.yaml) | Multi-tenant ([below](#multi-tenant)) and its recommended NetworkPolicies |
| [`deploy/helm/sendora`](https://github.com/sendora-app/sendora/tree/main/deploy/helm/sendora) | Helm chart for single, multi and Cluster ([below](#helm-chart)) |

With the single-tenant and multi-tenant flavours (SQLite) Sendora is a **single-instance** application: never run more than one replica. Several replicas need the Cluster flavour ([below](#cluster-flavour-preview)).

## Minimal (try it)

The minimal manifest asks the cluster's **default StorageClass** for a **2Gi** volume. Check first:

```sh
kubectl get storageclass      # one class should show "(default)"
```

No default class? Add `storageClassName: <name>` under the PVC's `spec:` in the manifest, or, for a test on one node, create a hostPath volume the claim binds to:

```yaml
apiVersion: v1
kind: PersistentVolume
metadata:
  name: sendora-test-pv
spec:
  capacity:
    storage: 2Gi
  accessModes:
    - "ReadWriteOnce"
  persistentVolumeReclaimPolicy: Retain
  claimRef:
    namespace: sendora
    name: sendora-data
  hostPath:
    path: /mnt/data/sendora
    type: DirectoryOrCreate
```

hostPath and most NFS provisioners do not enforce the size. To really cap storage, set the default storage quota under **Admin → Settings** (for example 2 GB) after the first sign-in. With several nodes, add a `nodeAffinity` to the PV so the pod always lands on the node that holds the data.

```sh
(umask 077; set -C; openssl rand 32 > database.key)      # back it up!
kubectl create namespace sendora
kubectl -n sendora create secret generic sendora-db-key --from-file=database.key=./database.key
kubectl apply -f https://raw.githubusercontent.com/sendora-app/sendora/main/deploy/kubernetes-minimal.yaml
kubectl -n sendora rollout status deploy/sendora
kubectl -n sendora logs deploy/sendora | grep "setup code"
kubectl -n sendora port-forward svc/sendora 8080:80
```

Open http://localhost:8080, enter the setup code, create the administrator, then forbid creating a new database:

```sh
kubectl -n sendora set env deploy/sendora SENDORA_DB_INITIALIZE=false
```

The minimal manifest runs a one-time init container as root to give the volume to UID 10001, so it meets the Pod Security Standard "baseline", not "restricted". It has resource limits, a read-only root filesystem with a `/tmp` emptyDir, and no service account token.

### Windows (PowerShell)

Windows has no `openssl` by default, and in Windows PowerShell 5.1 the `>` redirect re-encodes the output (in a test, 32 random bytes became a 72-byte file, which is not a valid key), so do not use `openssl rand 32 > database.key` there. Create the key with .NET instead; this was tested in Windows PowerShell 5.1 and PowerShell 7.7 (the file is exactly 32 bytes). Then run the same `kubectl` commands as above:

```powershell
$key = New-Object byte[] 32
$rng = [System.Security.Cryptography.RandomNumberGenerator]::Create()
$rng.GetBytes($key); $rng.Dispose()
[System.IO.File]::WriteAllBytes("$PWD\database.key", $key)
kubectl create namespace sendora
kubectl -n sendora create secret generic sendora-db-key --from-file=database.key=./database.key
```

The remaining commands (`kubectl apply`, `rollout status`, `logs`, `port-forward`, `set env`) are the same; on Windows use `Select-String "setup code"` instead of `grep "setup code"`.

## Production

Follow the [Kubernetes deployment](Kubernetes-Deployment). In short:

1. Create the `sendora-db-key` Secret (and `sendora-secrets` for SMTP and client secrets, mounted as files and used through `_FILE` variables).
2. Put settings in the `sendora-config` ConfigMap (`SENDORA_<SETTING>`); they are read-only in the admin screen.
3. Set `APP_URL` to the public HTTPS address and `SENDORA_TRUSTED_PROXIES` to your Ingress controller's range.
4. Make sure the volume is owned by UID 10001 (or uncomment the `volume-owner` init container on kind, minikube or k3s local-path).
5. Allow `SENDORA_DB_INITIALIZE="true"` only for the very first start; read the setup code from the pod log.
6. Add an Ingress with TLS (an example is commented at the end of `deploy/networkpolicy.yaml`) and tune body size and timeouts for large uploads and long downloads.
7. Recommended: apply [`deploy/networkpolicy.yaml`](https://github.com/sendora-app/sendora/blob/main/deploy/networkpolicy.yaml) after replacing its ingress-controller namespace placeholder (`kubernetes.io/metadata.name: ingress-controller-namespace`) with the namespace of your ingress controller or gateway; otherwise the default-deny policy blocks all traffic to Sendora. The manifest does not apply NetworkPolicies, because they only work on a CNI that enforces them (Calico, Cilium, Antrea, ...); others accept and silently ignore them. Re-applying a newer manifest does not delete policies an older version created.
8. Optionally use `/api/health/ready` as the readiness probe and pin the image by a verified digest ([Hardening guide](Hardening-Guide#44-verify-the-image-signature-provenance-and-sbom)).

Upgrading a 0.2 installation to 0.3 needs an offline conversion of the database and the stored files (`sendora-db upgrade-encryption`, `sendora-db files-reencrypt`) while Sendora is stopped; see [Upgrading from 0.2 to 0.3](Docker-Deployment#upgrading-from-02-to-03) and [Kubernetes deployment](Kubernetes-Deployment#offline-maintenance-with-sendora-db).

Object storage (optional): put `SENDORA_STORAGE_BACKEND` and the `SENDORA_STORAGE_S3_*`, `_AZURE_*` or `_GCS_*` settings in the ConfigMap and the secret key in the Secret (`_FILE`), and allow egress to the provider. See [Storage backends](Storage-Backends).

Sign-in with Microsoft Entra ID from the ConfigMap:

```yaml
SENDORA_PROVIDER_ENTRA_TYPE: entra
SENDORA_PROVIDER_ENTRA_TENANT_ID: 00000000-0000-0000-0000-000000000000
SENDORA_PROVIDER_ENTRA_CLIENT_ID: 00000000-0000-0000-0000-000000000000
# secret: SENDORA_PROVIDER_ENTRA_CLIENT_SECRET_FILE from the Secret
# redirect URI to register: https://<host>/api/auth/oidc/config-entra/callback
```

## Multi-tenant

One pod can serve many organisations on `<slug>.<base domain>` with a platform console on `admin.<base domain>`. Start from [`deploy/kubernetes-multi-tenant.yaml`](https://github.com/sendora-app/sendora/blob/main/deploy/kubernetes-multi-tenant.yaml):

| Step | Action |
|---|---|
| 1 | Point a wildcard DNS record `*.sendora.example.com` to the ingress controller and have cert-manager issue a wildcard certificate (DNS-01). |
| 2 | Replace `sendora.example.com` in the manifest; set `SENDORA_TRUSTED_PROXIES` to the ingress controller's range. The manifest enables multi-tenant mode with `SENDORA_MULTI_TENANT: "true"` (an alias of `SENDORA_FLAVOUR=multi`). |
| 3 | Create the `sendora-db-key` Secret (the master key) and, for the platform SMTP server, `sendora-platform-smtp`. |
| 4 | Apply with `SENDORA_DB_INITIALIZE: "true"` for the first start only; read `platform console setup code` from the pod log. |
| 5 | Open `https://admin.sendora.example.com`, create the first platform administrator and enrol an authenticator, then create tenants. |
| 6 | Recommended, when your CNI enforces NetworkPolicy: replace the ingress-controller namespace placeholder in `deploy/networkpolicy-multi-tenant.yaml` and apply it. |

Details: [Kubernetes deployment](Kubernetes-Deployment#multi-tenant-deployment) and [Multi-tenant](Multi-Tenant).

## Helm chart

[`deploy/helm/sendora`](https://github.com/sendora-app/sendora/tree/main/deploy/helm/sendora) installs the application in one of the three flavours (`flavour: single | multi | cluster`). It never deploys PostgreSQL, certificates, DNS, an ingress controller or storage classes; you provide those. Pods meet the "restricted" Pod Security Standard; Ingress, NetworkPolicy and PodDisruptionBudgets are optional values. Requires Kubernetes 1.27 or newer and Helm 3.14 or newer.

```sh
kubectl create namespace sendora
kubectl -n sendora create secret generic sendora-master-key --from-file=database.key=./database.key
# my-values.yaml sets flavour and masterKey.existingSecret: sendora-master-key
helm install sendora deploy/helm/sendora -n sendora -f my-values.yaml
```

Start from one of the `values-*-example.yaml` files in the chart. Values, the master key as a directory of versions, upgrades and backups: [docs/helm.md](https://github.com/sendora-app/sendora/blob/main/docs/helm.md).

## Cluster flavour (preview)

The Cluster flavour runs several `web` and `controller` replicas against **PostgreSQL 18 on CloudNativePG that you supply**. It starts empty: there is no migration from a single-tenant or multi-tenant (SQLite) installation. Install it with the Helm chart (`flavour: cluster`) after checking the prerequisites in the [Cluster quickstart](https://github.com/sendora-app/sendora/blob/main/docs/cluster/QUICKSTART.md); see also [Choosing a flavour](https://github.com/sendora-app/sendora/blob/main/docs/CHOOSING-A-FLAVOUR.md).
