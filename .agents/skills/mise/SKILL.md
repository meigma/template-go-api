---
name: mise
description: >
  Operate mise as the source of truth for tool versions and integrity in
  template-go-api. Use when changing mise.toml or mise.lock, updating Go or a
  development/release CLI, resolving PATH or trust failures, or maintaining the
  local image tasks.
---

# mise

mise provisions the language runtimes and CLIs used by local development, Moon,
CI, the reusable release unit, and the local image build. Treat `mise.toml` and
`mise.lock` as one reviewed unit. Do not declare a second version in Moon or
install a project tool outside mise.

## Verified contract

- mise is `2026.6.14` in the repository workflows.
- Release tools are Go `1.26.6`, GoReleaser `2.17.1`, GitHub CLI `2.97.0`,
  Syft `1.51.0`, Cosign `3.1.3`, Melange `0.59.1`, and apko `1.2.37`.
- The guidance is grounded in `mise.toml`, `mise.lock`, `go.mod`, `moon.yml`,
  `.github/workflows/{ci,release,security-scan}.yml`, `melange.yaml`, and
  `apko.yaml`.

The full-SHA-pinned `meigma/release` unit installs its matching `release-cli`
through the unit's sibling setup action. `release-cli` is not a separate
consumer pin in `mise.toml`. Do not add an independent CLI version: the selected
release-unit commit defines the workflows, setup action, CLI stamp, and checksum
signer identities together.

## Use this skill when

- Bumping or adding a tool in `mise.toml` and `mise.lock`.
- Diagnosing a missing tool, an unexpected executable on PATH, or a locked
  installation failure.
- Maintaining `image-local` or `stack-up`.
- Explaining how Moon, CI, or the reusable release workflows obtain tools.

## Ownership rules

1. mise manages tool and environment lifecycle. Moon remains the development
   task runner and CI gate.
2. Add project tools with an explicit verifying backend such as `aqua:`. Do not
   use `go install`, Homebrew, npm globals, pipx, Cargo, or manual downloads for
   repository tooling.
3. Edit `mise.toml`, run `mise lock` for all four supported platforms, and
   commit `mise.toml` and the generated `mise.lock` together.
4. Never hand-edit `mise.lock`.
5. Keep general build, format, lint, test, and code-generation tasks in
   `moon.yml`. The only mise tasks are the container conveniences
   `image-local` and `stack-up`.

## Repository wiring

`mise.toml` pins:

- Go `1.26.6` and Python `3.14.3`;
- `golangci-lint`, sqlc, mockery, goose, uv, and Moon for development; and
- GoReleaser `2.17.1`, GitHub CLI `2.97.0`, Syft `1.51.0`, Cosign `3.1.3`,
  Melange `0.59.1`, and apko `1.2.37` for the release and image paths.

`GOTOOLCHAIN=local` prevents Go from downloading a different toolchain and must
match the `go 1.26.6` directive in `go.mod`. The CI job also sets this
environment because mise-action shims do not propagate the repository's
`[env]` block into that workflow context.

Moon uses `toolchains.default: system`, so its commands resolve the executables
that mise places on PATH. `moon.yml` includes `mise.toml` and `mise.lock` in the
relevant input groups so tool changes invalidate affected task results.

The normal CI workflow uses `jdx/mise-action` to install the locked toolset.
Reusable release workflows consume the same consumer pins but use the
full-SHA-selected `release-cli` from `meigma/release`.

## Lockfile behavior

`mise.lock` is generated. Each tool records a version, backend, and platform
entry for:

- `linux-x64`;
- `linux-arm64`;
- `macos-x64`; and
- `macos-arm64`.

`settings.locked = true` requires a pre-resolved URL for the current platform.
Checksums and provenance fields depend on the selected backend and upstream
release metadata. Do not claim every tool has provenance verification. In this
repository, sqlc has locked URLs but no upstream checksum; that is expected.

## Bump a tool

1. Edit the exact version in `mise.toml` without changing its backend.
2. Re-resolve every supported platform:

   ```bash
   mise lock --platform linux-x64,linux-arm64,macos-x64,macos-arm64
   ```

3. Confirm the changed tool has four platform entries.
4. Commit `mise.toml` and `mise.lock` together.

Use `mise outdated` to inspect available updates. `mise upgrade <tool> --bump`
can edit and lock in one operation, but the explicit edit plus `mise lock`
sequence produces the repository's expected review shape.

## Local image tasks

`mise run image-local` is the supported local build. It:

1. resolves the host Go architecture and maps it to the corresponding APK
   architecture;
2. compiles a static Linux binary with development version, commit, and date
   values into `.image-local/application`;
3. asks Melange to package that staged file as `template-go-api`;
4. asks apko to assemble the host-architecture image; and
5. loads and retags it as `template-go-api:dev`.

The task passes Melange `--source-dir .image-local`, `--out-dir packages`, and
`--vars-file .melange-vars.local.json`. It passes apko
`--repository-append ./packages` and `--keyring-append ./melange.rsa.pub`.
Melange does not compile Go.

`mise run stack-up` depends on `image-local` and then runs
`docker compose up`. Docker must be running because Melange uses its Docker
runner and apko produces an image tarball for Docker.

The gitignored local outputs are `.image-local/`,
`.melange-vars.local.json`, `melange*.rsa*`, `packages/`, and `image.tar`.
Do not commit them.

## Worktree trust

Worktrees under `.wt/` can cause mise to discover both the worktree config and
the parent checkout config. Trust the current directory and its parents, then
inspect the result:

```bash
mise trust --all
mise trust --show
```

## Inspection

```bash
mise ls
mise current
mise which goreleaser
mise outdated
mise doctor
mise exec -- goreleaser --version
```

`mise install` installs tools but does not activate them in the current shell.
Use shell activation, `mise exec --`, `mise run`, or mise shims.

## Command reference

See [references/mise-commands.md](references/mise-commands.md) for the
version-stamped command and flag map.
