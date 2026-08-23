# Melange Command Map

Repository-specific reference for Melange `0.59.1`, pinned in `mise.toml` as
`aqua:chainguard-dev/melange` and locked in `mise.lock`. Prefer
`mise exec -- melange <command> --help` when the pinned version changes.

## Supported entry point

Build the complete local image through the mise task:

```bash
mise run image-local
```

This task compiles `.image-local/application` before invoking Melange. Do not
run Melange against the repository source as a substitute for that compilation.

## `melange build`

`melange build` packages the staged `application` file according to
`melange.yaml`.

The local task uses these arguments:

| Argument | Repository contract |
| --- | --- |
| `melange.yaml` | Package configuration. |
| `--arch x86_64` or `--arch aarch64` | APK architecture mapped from Go `amd64` or `arm64`. |
| `--runner docker` | Linux package sandbox used by local and security-scan builds. |
| `--signing-key melange.rsa` | Ephemeral APK signing key. |
| `--source-dir .image-local` | Directory containing the compiled file named `application`. |
| `--out-dir packages` | Repository passed to apko with `--repository-append ./packages`. |
| `--vars-file .melange-vars.local.json` | JSON containing the package `version` variable. |

The security scan uses the same command shape with
`--source-dir scan-input`, `--arch x86_64`, and
`--vars-file melange-vars.json`.

`melange.yaml` contains no source-build pipeline. It installs `application` as
`/usr/bin/template-go-api` with mode `0755` and ownership `0:0`.

## `melange keygen`

Direct local and scan builds create an ephemeral package-signing key:

```bash
mise exec -- melange keygen melange.rsa
```

The command writes `melange.rsa` and `melange.rsa.pub`. Pass the private key to
`melange build --signing-key` and the public key to
`apko build --keyring-append`. Both files are build artifacts and must remain
uncommitted.

The reusable release unit does not depend on this fixed filename.
`release-cli image build` creates and manages its own key under the build
scratch directory.

## Architecture names

| Go and apko | Melange and APK |
| --- | --- |
| `amd64` | `x86_64` |
| `arm64` | `aarch64` |

Pass the APK name to `melange build --arch`. Passing the Go name would diverge
from the repository's local and security-scan commands.

## Package version

`package.version` reads `${{vars.version}}`. Local and scan builds supply
`0.0.0`; the reusable release image build supplies the stable release version.
Release Please does not edit `melange.yaml`, and this repository does not use
`melange bump`.

## Release ownership

The production caller does not run a repository-local Melange build job.
`go-oci-build.yml` invokes the full-SHA-selected `release-cli`, which stages the
GoReleaser binaries as `application` and runs Melange for both architectures.
The reusable release unit then owns apko locking and assembly, image
verification, publication, signing, SBOM attestations, and provenance.

Do not add standalone provenance generation to the local Melange command.
