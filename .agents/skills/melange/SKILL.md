---
name: melange
description: >
  Package the staged template-go-api Linux binary as a signed Wolfi APK. Use
  when editing melange.yaml, changing the staged application contract, or
  debugging the local, security-scan, or reusable release image build.
---

# Melange

Melange packages an already compiled Linux binary. It does not compile Go in
this repository. `melange.yaml` installs the staged file named `application` as
`/usr/bin/template-go-api`; apko then installs the resulting APK into the image.

## Verified contract

- Melange is `0.59.1`, pinned as
  `aqua:chainguard-dev/melange` in `mise.toml` and locked in `mise.lock`.
- The guidance is grounded in `melange.yaml`, the `image-local` task in
  `mise.toml`, `.github/workflows/security-scan.yml`, and the v0.1.17
  `meigma/release` Go image contract.
- The `mise` skill owns tool installation. The `apko` skill owns the runtime
  image configuration and direct local assembly.

## Use this skill when

- Editing package metadata or the install destination in `melange.yaml`.
- Changing how a compiled binary is staged as `application`.
- Debugging APK architecture mapping, package signing, or the handoff to apko.
- Reasoning about the reusable release unit's OCI build.

## Ownership rules

1. GoReleaser produces the canonical Linux release binaries. The reusable
   release unit verifies those bytes before the image build.
2. Local and security-scan builds compile the application first. Melange only
   packages the staged output.
3. The pipeline must remain a direct install of `application`. Do not add a Go
   toolchain package, source compilation, or ldflags to `melange.yaml`.
4. `package.version` is `${{vars.version}}`. Release Please does not own a
   version marker in this file.
5. Runtime packages belong in `apko.yaml`. Melange's build environment contains
   only the package tools needed to install the staged file.
6. Signing keys are ephemeral. Never commit `melange*.rsa` or
   `melange*.rsa.pub`.

## `melange.yaml`

The package contract is:

- package name `template-go-api`;
- target APK architectures `x86_64` and `aarch64`;
- version supplied as the `version` build variable, with `0.0.0` as the local
  fallback;
- the Wolfi repository and signing keyring;
- `busybox` in the build environment for `install`; and
- one pipeline command that installs `application` with mode `0755` and
  ownership `0:0` at `/usr/bin/template-go-api`.

There is no license field because this template does not claim a license.

## Local image build

Run the repository task:

```bash
mise run image-local
```

The task performs these operations in order:

1. Map Go `amd64` to APK `x86_64`, or Go `arm64` to APK `aarch64`.
2. Compile `./cmd/template-go-api` with
   `CGO_ENABLED=0 GOOS=linux GOARCH=<host>` into
   `.image-local/application`. The Go build stamps the development version,
   commit, and date.
3. Generate an ephemeral `melange.rsa` key.
4. Write `{"version":"0.0.0"}` to `.melange-vars.local.json`.
5. Run `melange build` with the selected APK architecture,
   `--runner docker`, `--source-dir .image-local`, `--out-dir packages`,
   `--vars-file .melange-vars.local.json`, and the ephemeral signing key.
6. Pass `packages/` and `melange.rsa.pub` to apko.

The staged input is deliberately outside the Go source tree. Changing
`--source-dir` back to `.` would widen the package build input and obscure the
binary handoff.

## Security scan

The `container-vulnerability-scan` job builds only Linux `amd64`. It compiles
the binary into `scan-input/application`, maps the package architecture to
`x86_64`, and invokes Melange with `--source-dir scan-input`,
`--out-dir packages`, and `--vars-file melange-vars.json`. The job then builds
and scans a local apko image. It does not use a separate release rehearsal
workflow.

## Reusable release image build

`.github/workflows/release.yml` delegates the production OCI path to the
full-SHA-pinned `meigma/release` unit:

1. `go-pre-publish.yml` runs GoReleaser and projects the verified Linux
   `amd64` and `arm64` binaries as the canonical OCI inputs.
2. `go-oci-build.yml` verifies the artifact handoff and invokes its matching
   `release-cli`.
3. `release-cli image build` stages each verified binary as `application`,
   creates the ephemeral Melange signing key, builds both APK repositories,
   locks the apko inputs, and composes the OCI layout and architecture SBOMs.
4. The reusable OCI publisher owns registry publication, signing, and
   attestations.

Do not add a release-only Melange job to this repository or rebuild the Go
command in Melange. A second compilation would break the canonical-binary
contract.

## Signing handoff

Direct local and scan builds pass `--signing-key melange.rsa` to Melange. apko
must receive the matching public key with
`--keyring-append ./melange.rsa.pub` and the generated repository with
`--repository-append ./packages`.

In the reusable release path, `release-cli` owns key generation, paths, APK
verification, and the apko handoff. The private key remains in its scratch
directory.

## Gotchas

- Melange uses APK architecture names: `x86_64` and `aarch64`. Go and apko use
  `amd64` and `arm64`.
- The direct local and scan invocations require `--runner docker`; Docker must
  be running.
- `application` must be a compiled Linux executable before Melange starts.
- Package version changes arrive through `vars.version`; do not run
  `melange bump`.
- Image signing, SBOM attestations, and provenance are release-unit
  responsibilities. Do not add local provenance or attestation workflow files.

## Command reference

See [references/melange-commands.md](references/melange-commands.md) for the
version-stamped command reference.
