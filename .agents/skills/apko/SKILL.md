---
name: apko
description: >
  Maintain the Dockerfile-free template-go-api runtime image. Use when changing
  apko.yaml, runtime packages, the nonroot account, local/security image builds,
  or the reusable release unit's OCI assembly contract. Pairs with the melange
  and mise skills.
---

# apko

apko assembles the runtime filesystem from the signed
`template-go-api` APK and the declared Wolfi packages. Direct local and
security-scan builds invoke `apko build`. The production release delegates
locking, assembly, verification, publication, signing, and attestations to the
full-SHA-selected `meigma/release` unit and its `release-cli`.

## Verified contract

- apko is `1.2.37`, pinned as `aqua:chainguard-dev/apko` in `mise.toml` and
  locked in `mise.lock`.
- The guidance is grounded in `apko.yaml`, `melange.yaml`, the `image-local`
  task, `.github/workflows/{release,security-scan}.yml`, and the v0.1.17
  `meigma/release` image contract.
- The image runs `/usr/bin/template-go-api` as UID/GID 65532 and includes CA
  certificates and timezone data.

## Use this skill when

- Adding or removing a runtime Wolfi package.
- Editing the entrypoint, account, architectures, environment, or OCI
  annotations in `apko.yaml`.
- Maintaining the `image-local` or security-scan `apko build` command.
- Debugging the reusable release unit's OCI input or output contract.

## Ownership rules

1. The runtime filesystem is declared in `apko.yaml`. Do not add a Dockerfile,
   `FROM`, `RUN`, a shell, a package manager, or imperative image mutations.
2. GoReleaser owns the canonical release binary. Melange installs the staged
   `application` into the signed APK. apko installs that APK; it never compiles
   the command.
3. Keep the runtime nonroot. Do not change UID/GID 65532 or the entrypoint for
   convenience.
4. Local and scan builds append the generated APK repository and ephemeral
   public key on the command line. Do not commit those build-specific paths to
   `apko.yaml`.
5. Release Please does not own any value or version marker in `apko.yaml`.
6. Do not call `apko publish` from the consumer release workflow.
   `release-cli` owns release assembly and the reusable OCI publisher owns
   registry mutation, recursive signing, SBOM attestations, and provenance.

## `apko.yaml`

The load-bearing configuration is:

- Wolfi `os` repository and signing key;
- runtime packages `wolfi-baselayout`, `ca-certificates-bundle`, `tzdata`, and
  `template-go-api`;
- entrypoint `/usr/bin/template-go-api`;
- `nonroot` user and group with UID/GID 65532 and `run-as: 65532`;
- `PATH=/usr/bin` and
  `SSL_CERT_FILE=/etc/ssl/certs/ca-certificates.crt`;
- architectures `amd64` and `arm64`; and
- title, description, and source OCI annotations for
  `meigma/template-go-api`.

The file has no committed application version and no license annotation. The
reusable release build supplies release metadata and this template makes no
license claim.

## Local build

Run:

```bash
mise run image-local
```

The task compiles `.image-local/application`, packages it with Melange, and then
runs the equivalent of:

```bash
arch="$(mise exec -- go env GOARCH)"
mise exec -- apko build apko.yaml template-go-api:dev image.tar \
  --arch "$arch" \
  --repository-append ./packages \
  --keyring-append ./melange.rsa.pub
```

The repository append exposes the package produced by Melange. The keyring
append makes apko trust that package's ephemeral signature.

A single-architecture `apko build` creates the Docker tag
`template-go-api:dev-<arch>`. The task loads `image.tar` and retags it as
`template-go-api:dev`, which is the name used by `compose.yaml`.

## Security scan

The `container-vulnerability-scan` job builds Linux `amd64` into
`template-go-api:security-scan-amd64`, loads the tarball, and retags it as
`template-go-api:security-scan` before Trivy runs. Its apko command appends
`./packages` and `./melange.rsa.pub`, matching the local build contract.

## Reusable release image path

The consumer caller has four jobs: `release-assets`, `oci-image`,
`oci-publish`, and `github-release`. The image path is:

1. GoReleaser creates and signs the release bundle and projects its verified
   Linux binaries as the canonical image inputs.
2. `go-oci-build.yml` verifies that artifact handoff.
3. The release unit's `release-cli image build` stages each binary as
   `application`, builds signed APK repositories with Melange, creates a
   build-local apko lock, and composes an OCI layout with `amd64` and `arm64`
   manifests and architecture SBOMs.
4. `release-cli image verify` checks the layout, package contents, entrypoint,
   runtime user, annotations, binary digests, and SBOMs.
5. `publish-oci-image.yml` verifies the authoritative artifact and, when
   `publish-image` is true, publishes the digest-addressed image, signs it, and
   records provenance and per-architecture SBOM attestations.

The initial caller keeps `publish-image: false`. The complete layout still
builds and verifies during rehearsal, but GHCR is not mutated.

## Locks and package resolution

`apko.yaml` contains no committed version marker or repository-specific lock.
Direct local and security-scan builds resolve current Wolfi packages. The
release unit creates a build-local lock after it has the exact staged APK
repositories, and its SBOMs and attestations record the release contents.

Do not commit `apko.lock.json`. A committed lock would bind future builds to a
stale application APK instead of the canonical binary for that release.

## Read-only inspection

Before inspecting packages from the local Melange output, include the same
repository and public key as the build:

```bash
mise exec -- apko show-packages apko.yaml \
  --repository-append ./packages \
  --keyring-append ./melange.rsa.pub
```

Use `mise exec -- apko show-config apko.yaml` to inspect the static image
configuration without building an image.

## Gotchas

- apko uses `amd64` and `arm64`; Melange uses `x86_64` and `aarch64`.
- Run Melange before a direct apko build so `packages/` and
  `melange.rsa.pub` exist.
- Keep both `--repository-append` and `--keyring-append`. Omitting either makes
  the staged application package unavailable or untrusted.
- The local build's arch-suffixed tag must be retagged before Compose uses it.
- Production publication is a reusable release-unit responsibility. Do not add
  registry login, `apko publish`, Cosign, Syft, or attestation steps to the
  consumer workflow.

## Command reference

See [references/apko-commands.md](references/apko-commands.md) for the
version-stamped command reference.
