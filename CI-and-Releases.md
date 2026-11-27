How continuous integration and image releases work for Sendora, how versions and the changelog are managed, and the checklist for cutting a release.

See also: [Testing](Testing), [Development-Setup](Development-Setup), [Installation-Docker](Installation-Docker), [Installation-Docker-Compose](Installation-Docker-Compose), [Installation-Kubernetes](Installation-Kubernetes).

## Workflows at a glance

| Workflow | File | Trigger | Result |
|---|---|---|---|
| CI | [`.github/workflows/ci.yml`](https://github.com/sendora-app/sendora/blob/main/.github/workflows/ci.yml) | push to `main`, every pull request; called by the release workflow | dependency audits, tests, image build and smoke test; nothing published |
| Release image | [`.github/workflows/release.yml`](https://github.com/sendora-app/sendora/blob/main/.github/workflows/release.yml) | push of a tag `v*.*.*`, or manual run from the tag | multi-arch image on `ghcr.io/sendora-app/sendora`, signed, with provenance and SBOM attestations |
| CodeQL | [`.github/workflows/codeql.yml`](https://github.com/sendora-app/sendora/blob/main/.github/workflows/codeql.yml) | push to `main`, pull requests, weekly | code scanning for Go and JavaScript |
| Image scan | [`.github/workflows/image-scan.yml`](https://github.com/sendora-app/sendora/blob/main/.github/workflows/image-scan.yml) | weekly, manual | Trivy scan of `:latest`; results in code scanning; fails on a fixable HIGH/CRITICAL finding |
| Dependabot | [`.github/dependabot.yml`](https://github.com/sendora-app/sendora/blob/main/.github/dependabot.yml) | weekly | update PRs for Go modules, npm, the digest-pinned base images and the SHA-pinned actions (minor/patch grouped per ecosystem) |

All workflows start with `permissions: {}` or `contents: read` and grant more per job only where needed (release: `packages: write`, and for the merge job `id-token: write` and `attestations: write`). Every action is pinned to a full commit SHA with the version in a comment; checkouts use `persist-credentials: false`. No personal secrets are used; the registry login uses the workflow's own `GITHUB_TOKEN`. See also [`docs/compliance/VULNERABILITY-AND-DEPENDENCY-MANAGEMENT.md`](https://github.com/sendora-app/sendora/blob/main/docs/compliance/VULNERABILITY-AND-DEPENDENCY-MANAGEMENT.md).

## CI (`ci.yml`)

Three jobs, in sequence:

```
web  ──►  go  ──►  image
  └──────────────────┘ (image needs web and go)
```

### Job `web`

1. `actions/setup-node` with Node 22 and npm cache keyed on `web/package-lock.json`.
2. `npm --prefix web ci`
3. `npm --prefix web audit --omit=dev --audit-level=high`: a known high or critical vulnerability in a dependency shipped in the browser bundle fails the build.
4. `node --test web/src/*.test.mjs` (includes the translation checks, see [Internationalisation](Internationalisation)).
5. `npm --prefix web run build`
6. Uploads `web/dist` as artifact `web-dist` (kept 1 day).

### Job `go`

1. Downloads `web-dist` into `web/dist`, so `//go:embed all:web/dist` in `main.go` compiles.
2. Builds the **SQLCipher toolchain image** from the Dockerfile's `sqlcipher` stage:

   ```sh
   docker build --target sqlcipher -t sendora-sqlcipher .
   ```

   That stage (`golang:1.26-trixie`, pinned by digest) downloads SQLCipher v4.20.0 from GitHub, verifies its SHA-256, builds `libsqlcipher.so.0` with `SQLITE_HAS_CODEC`, installs a `sqlcipher.pc` for `pkg-config` and checks `PRAGMA cipher_version` starts with `4.20.0`. See the [`Dockerfile`](https://github.com/sendora-app/sendora/blob/main/Dockerfile). Tests therefore run against exactly the engine that ships in the image.
3. Runs `govulncheck ./...` (`golang.org/x/vuln/cmd/govulncheck@v1.10.0`) inside that image: a known vulnerability in reachable code of a Go dependency or the standard library fails the build.
4. Runs vet and tests inside that image **as the runner's user, not root**:

   ```sh
   docker run --rm --user "$(id -u):$(id -g)" -v "$PWD":/src -w /src \
     -e CGO_ENABLED=1 -e HOME=/tmp -e GOCACHE=/tmp/gocache -e GOMODCACHE=/tmp/gomod -e GOFLAGS=-buildvcs=false \
     sendora-sqlcipher sh -c 'go vet ./... && go test -race -count=1 -timeout 40m ./...'
   ```

   - Non-root, because some tests rely on file permissions being enforced (as root `TestImportApplyWithoutLocalPasswordAndBackupFailure` would skip; see [Testing](Testing#tests-skipped-as-root)).
   - `HOME`, `GOCACHE`, `GOMODCACHE` point to `/tmp` because the non-root user has no writable home in the image.
   - `-buildvcs=false` turns off Go's VCS stamping, which would otherwise need a working `git` view of the bind-mounted checkout inside the container.
   - `-timeout 40m`: the `-race` run of `internal/app` exceeds Go's default 10-minute limit (commit "CI: raise the Go test timeout").

### Job `image`

`docker build -t sendora:ci .`, then a **smoke test**: the image starts with a fresh key as in production (`--read-only`, `--tmpfs /tmp`, `--cap-drop ALL`, `no-new-privileges`), must answer `/sendora healthcheck` within two minutes, and its log must show `sqlcipher=4.20.0`. The image is not pushed.

CI does **not** run `node web/scripts/i18n-keys.mjs --check` separately; the same check is part of `i18n.test.mjs`.

## Release image (`release.yml`)

Trigger:

```yaml
on:
  push:
    tags: ["v*.*.*"]
  workflow_dispatch:
    inputs:
      version: { description: "Version to build (without v), e.g. 0.2.0", required: true }
```

Jobs:

```
prepare ──► ci (calls ci.yml for the tag) ──► build (amd64, arm64 natively) ──► merge
```

1. **prepare**: version = manual input or the tag name without `v`; must look like `1.2.3` or `1.2.3-rc.1`, and the run must be started **from the tag** `v<version>` (so the signature names the tag). A manual run refuses a version that is already published on ghcr.io.
2. **ci**: the complete CI workflow (audits, tests, image smoke test) for exactly that tag. No image is published when it fails.
3. **build**: one job per platform on a native runner (`ubuntu-24.04` and `ubuntu-24.04-arm`, no QEMU emulation), `build-args: VERSION=<version>` and `REVISION=<commit>` (OCI labels, `-X main.version=...`), pushed by digest. BuildKit provenance/SBOM are off here.
4. **merge**: creates the multi-arch manifest list with the tags from `docker/metadata-action`:

   | Tag | Example for `v0.2.0` |
   |---|---|
   | `type=semver,pattern={{version}}` | `0.2.0` |
   | `type=semver,pattern={{major}}.{{minor}}` | `0.2` |
   | `type=raw,value=latest,enable=...` | `latest` (only on a tag push of a non-pre-release) |

   then attaches a **GitHub build-provenance attestation** (`actions/attest-build-provenance`), generates an SPDX SBOM (`anchore/sbom-action`) and attaches it as an **SBOM attestation** (`actions/attest-sbom`), and signs the index digest **keylessly with cosign** (the certificate names `release.yml` and the tag).

Things to know:

- `latest` only moves on a tag push; a manual run (possibly for an older version) and a pre-release do not touch it.
- A published version is never rebuilt or overwritten.
- Images up to and including 0.1.4 have no signature or GitHub attestations.
- **Package visibility**: the workflow cannot set it. A new package on ghcr.io is private until it is set to public under the package settings on GitHub (also described in [Kubernetes deployment](Kubernetes-Deployment)). This was a one-time step for `ghcr.io/sendora-app/sendora`; check it again if the package is ever recreated.
- Verify a release (commands from [`SECURITY.md`](https://github.com/sendora-app/sendora/blob/main/SECURITY.md#verifying-release-images)):

  ```sh
  cosign verify ghcr.io/sendora-app/sendora@sha256:<digest> \
    --certificate-identity-regexp '^https://github.com/sendora-app/sendora/.github/workflows/release.yml@refs/tags/v' \
    --certificate-oidc-issuer https://token.actions.githubusercontent.com
  gh attestation verify oci://ghcr.io/sendora-app/sendora:<version> -R sendora-app/sendora
  gh attestation verify oci://ghcr.io/sendora-app/sendora:<version> -R sendora-app/sendora \
    --predicate-type https://spdx.dev/Document/v2.3
  ```

## Versioning

- [Semantic versioning](https://semver.org): `MAJOR.MINOR.PATCH`, tags `vX.Y.Z`.
- **0.1.2**: encryption of shared files at rest, administrators can no longer see other users' shares, and a new floating interface with a folder tree for uploads.
- **0.1.3**: the running version is shown in the footer for signed-in users.
- **0.1.4**: a wrong database key is reported as such (`database cannot be read with supplied key`); documentation for Windows.
- **0.1.5**: tamper-evident audit log with an auditor role and forwarding, share file format v2, access review, sessions, account disable, GDPR export/erasure, step-up, password screening, maximum age and history, signed images with attestations, Debian 13 "trixie". Everyone signs in again after the upgrade.
- **0.2.0**: pluggable object storage (S3-compatible, Azure Blob, Google Cloud Storage; encrypted before upload, migration, remote backup copies), optional multi-tenancy with a platform console, conversion wizard and `tenant-import`, one binary (`sendora-db` is a link to `sendora`), live password feedback. Single-tenant installations are unchanged by default.
- While on 0.x: new features or behaviour changes → minor (`0.2.0`); fixes only → patch (`0.1.5`). Changes that require operator action (new required variable, offline migration) must be called out in the changelog.
- Database migrations are additive only (`CONTRIBUTING.md`; the one exception is the removal of the old event log in 0.1.5), so upgrades within the same major version must not need manual database work. See [Data-Model-and-Migrations](Data-Model-and-Migrations).
- The version string appears in:

  | Place | Value |
  |---|---|
  | `main.go` | `var version = "dev"` (local builds) |
  | `Dockerfile` | `ARG VERSION=0.2.0` (default for local `docker build`, in the build and runtime stages) |
  | release workflow | from the tag |
  | `deploy/kubernetes.yaml`, `deploy/kubernetes-minimal.yaml`, `deploy/kubernetes-multi-tenant.yaml` | `image: ghcr.io/sendora-app/sendora:0.2.0` (plus the `app.kubernetes.io/version` labels in `kubernetes.yaml`) |
  | `deploy/compose/.env.example` | `SENDORA_VERSION=0.2.0` |
  | `.github/workflows/release.yml` | example in the manual-run description |
  | `docs/quickstart-docker.md`, `docs/quickstart-kubernetes.md` and the wiki installation pages | example image tags |

  The running version is shown in the footer for signed-in users (`/api/users/me` returns `version`, read in `App.vue`) and to administrators under Admin → Statistics (`system.version` in `views/admin/Stats.vue`). It is deliberately not exposed on public pages or endpoints; a test (`TestVersionOnlyForSignedInUsers`) checks this.

## CHANGELOG conventions

[`CHANGELOG.md`](https://github.com/sendora-app/sendora/blob/main/CHANGELOG.md):

- Newest first. Work in progress goes under `## Unreleased`.
- A release heading is `## X.Y.Z (YYYY-MM-DD)`.
- Sub-sections as used in earlier releases: `### Features`, `### Security`, `### Known limitations`; small entries under `Unreleased` are plain bullets, fixes start with `Fixed:`.
- Write for operators: what changed for them, not which file changed. Mention new environment variables, changed defaults and required manual steps.
- No personal data, real hostnames or credentials.

## Release checklist

1. **Main is green**: last CI run on `main` passed (web, go, image) and CodeQL has no new alerts.
2. **Local checks** (optional but recommended): `node --test web/src/*.test.mjs`, `go vet ./...`, `go test -race -count=1 -timeout 40m ./...` in the toolchain container.
3. **Manual checks** from [Testing](Testing#manual-and-black-box-checks-before-a-release) for the areas the release touches.
4. **Changelog**: rename `## Unreleased` to `## X.Y.Z (YYYY-MM-DD)`, add a fresh empty `## Unreleased` above it, review the entries.
5. **Version references**: update `ARG VERSION` in the `Dockerfile`, image tags in `deploy/kubernetes.yaml` and `deploy/kubernetes-minimal.yaml`, `SENDORA_VERSION` in `deploy/compose/.env.example`, and the examples in `docs/quickstart-docker.md` and [Kubernetes deployment](Kubernetes-Deployment). Commit ("Release X.Y.Z") and let CI pass.
6. **Tag and push**:

   ```sh
   git tag -a vX.Y.Z -m "Sendora X.Y.Z"
   git push origin vX.Y.Z
   ```

7. **Watch the "Release image" run** in GitHub Actions (it runs the full CI for the tag first).
8. **Verify the image** from a machine that is not logged in to ghcr.io (proves the package is public):

   ```sh
   docker pull ghcr.io/sendora-app/sendora:X.Y.Z
   docker buildx imagetools inspect ghcr.io/sendora-app/sendora:X.Y.Z   # amd64 + arm64 present
   docker run --rm --entrypoint /usr/local/bin/sendora-db ghcr.io/sendora-app/sendora:X.Y.Z 2>&1 | head -1   # prints the usage line: tool present
   ```

   and verify the signature and attestations with the commands above.

   Then run one quick start against the pulled image (Docker, `deploy/compose/`, `deploy/kubernetes-minimal.yaml`) and check the version under Admin → Statistics.
9. **GitHub release**: create a release for the tag with the changelog section as text.
10. **Examples**: confirm the Compose and Kubernetes examples and the wiki pages [Installation-Docker-Compose](Installation-Docker-Compose) and [Installation-Kubernetes](Installation-Kubernetes) name the new version.
