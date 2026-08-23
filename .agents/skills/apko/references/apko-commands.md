# apko Command Map

Repository-specific reference for apko `1.2.37`, pinned in `mise.toml` as
`aqua:chainguard-dev/apko` and locked in `mise.lock`. Prefer
`mise exec -- apko <command> --help` when the pinned version changes.

## Supported local entry point

Build and load the complete host-architecture image with:

```bash
mise run image-local
```

The task compiles the Linux application, packages it with Melange, and invokes
apko only after the signed APK repository exists.

## `apko build`

Direct local and security-scan paths use:

```text
apko build <config.yaml> <tag> <output.tar> [flags]
```

Repository arguments:

| Argument | Repository contract |
| --- | --- |
| `apko.yaml` | Runtime image configuration. |
| `template-go-api:dev` or `template-go-api:security-scan` | Local image tag. |
| `image.tar` or `scan.tar` | Tarball loaded into Docker. |
| `--arch amd64` or `--arch arm64` | One Go/apko architecture. |
| `--repository-append ./packages` | Melange's generated APK repository. |
| `--keyring-append ./melange.rsa.pub` | Public key for the generated APK signature. |

Both append flags are required. `apko.yaml` intentionally contains neither the
ephemeral repository path nor the ephemeral key.

The local task passes the host architecture and retags
`template-go-api:dev-<arch>` as `template-go-api:dev`. The security scan passes
`amd64` and retags `template-go-api:security-scan-amd64` as
`template-go-api:security-scan`.

## `apko show-config`

Inspect the static image configuration:

```bash
mise exec -- apko show-config apko.yaml
```

This does not add the direct-build repository or key because they are
build-specific command-line inputs.

## `apko show-packages`

After `mise run image-local` has created `packages/` and
`melange.rsa.pub`, inspect the resolved package set with:

```bash
mise exec -- apko show-packages apko.yaml \
  --repository-append ./packages \
  --keyring-append ./melange.rsa.pub
```

The output includes `wolfi-baselayout`, `ca-certificates-bundle`, `tzdata`, and
the generated `template-go-api` package with the versions resolved for that
invocation.

## `apko lock`

The consumer repository does not commit an apko lock. The production
`release-cli image build` command creates a build-local lock after it has
verified and staged the exact GoReleaser binaries and built their APK
repositories. Local and security-scan builds resolve current Wolfi packages.

Do not run `apko lock` to create `apko.lock.json` in the repository. Such a lock
would pin an application APK from an earlier build.

## `apko publish`

This command exists in apko but is not part of the consumer release path. Do not
add it to `.github/workflows/release.yml`.

The pinned `meigma/release` unit owns the production sequence:

1. `release-cli image build` composes the locked OCI layout.
2. `release-cli image verify` checks its contents and metadata.
3. `publish-oci-image.yml` verifies the authoritative artifact.
4. With `publish-image: true`, the publisher pushes the digest-addressed image,
   recursively signs it, records provenance, and attaches per-architecture
   SBOM attestations.

During the initial rehearsal, `publish-image: false` leaves the verified layout
in workflow artifacts and does not mutate GHCR.

## Version

Confirm that mise resolves the required binary:

```bash
mise exec -- apko version
```

The output must identify apko `1.2.37` for the current repository contract.
