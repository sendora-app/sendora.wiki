Two manifests: a bare minimum to try Sendora, and a hardened production example.

| Manifest | Use |
|---|---|
| [`deploy/kubernetes-minimal.yaml`](https://github.com/sendora-app/sendora/blob/main/deploy/kubernetes-minimal.yaml) | First try: volume, one pod, service, port-forward |
| [`deploy/kubernetes.yaml`](https://github.com/sendora-app/sendora/blob/main/deploy/kubernetes.yaml) | Production starting point: namespace with Pod Security "restricted", own ServiceAccount without token, ConfigMap, Secrets, read-only non-root pod, probes, default-deny NetworkPolicies, optional Ingress |

Sendora is a **single-instance** application (SQLite): never run more than one replica.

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
  accessModes: ["ReadWriteOnce"]
  persistentVolumeReclaimPolicy: Retain
  claimRef: { namespace: sendora, name: sendora-data }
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

The minimal manifest runs a one-time init container as root to give the volume to UID 10001, so it meets the Pod Security Standard "baseline", not "restricted". Since 0.1.5 it has resource limits, a read-only root filesystem with a `/tmp` emptyDir, and no service account token.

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
6. Enable the Ingress with TLS and tune body size and timeouts for large uploads and long downloads.
7. Replace the ingress-controller namespace placeholder in the `sendora` NetworkPolicy (`kubernetes.io/metadata.name: ingress-controller-namespace`) with the namespace of your ingress controller or gateway; otherwise the default-deny policy blocks all traffic to Sendora. NetworkPolicies need a CNI that enforces them (Calico, Cilium, ...).
8. Optionally use `/api/health/ready` as the readiness probe and pin the image by a verified digest ([Hardening guide](Hardening-Guide#44-verify-the-image-signature-provenance-and-sbom)).

Object storage (0.2.0, optional): put `SENDORA_STORAGE_BACKEND` and the `SENDORA_STORAGE_S3_*`, `_AZURE_*` or `_GCS_*` settings in the ConfigMap and the secret key in the Secret (`_FILE`), and allow egress to the provider. See [Storage backends](Storage-Backends).

Sign-in with Microsoft Entra ID from the ConfigMap:

```yaml
SENDORA_PROVIDER_ENTRA_TYPE: entra
SENDORA_PROVIDER_ENTRA_TENANT_ID: 00000000-0000-0000-0000-000000000000
SENDORA_PROVIDER_ENTRA_CLIENT_ID: 00000000-0000-0000-0000-000000000000
# secret: SENDORA_PROVIDER_ENTRA_CLIENT_SECRET_FILE from the Secret
# redirect URI to register: https://<host>/api/auth/oidc/config-entra/callback
```

## Multi-tenant (0.2.0)

One pod can serve many organisations on `<slug>.<base domain>` with a platform console on `admin.<base domain>`. Start from [`deploy/kubernetes-multi-tenant.yaml`](https://github.com/sendora-app/sendora/blob/main/deploy/kubernetes-multi-tenant.yaml):

| Step | Action |
|---|---|
| 1 | Point a wildcard DNS record `*.sendora.example.com` to the ingress controller and have cert-manager issue a wildcard certificate (DNS-01). |
| 2 | Replace `sendora.example.com` in the manifest; set `SENDORA_TRUSTED_PROXIES` to the ingress controller's range; replace the ingress-controller namespace placeholder in the `sendora` NetworkPolicy. |
| 3 | Create the `sendora-db-key` Secret (the master key) and, for the platform SMTP server, `sendora-platform-smtp`. |
| 4 | Apply with `SENDORA_DB_INITIALIZE: "true"` for the first start only; read `platform console setup code` from the pod log. |
| 5 | Open `https://admin.sendora.example.com`, create the first platform administrator and enrol an authenticator, then create tenants. |

Details: [Kubernetes deployment](Kubernetes-Deployment#multi-tenant-deployment) and [Multi-tenant](Multi-Tenant).
