# publisher-pubdev

[![Latest Release](https://img.shields.io/github/v/release/SemRels/publisher-pubdev?label=version&color=blue)](https://github.com/SemRels/publisher-pubdev/releases/latest)
[![CI](https://github.com/SemRels/publisher-pubdev/actions/workflows/ci.yml/badge.svg)](https://github.com/SemRels/publisher-pubdev/actions/workflows/ci.yml)
[![License](https://img.shields.io/github/license/SemRels/publisher-pubdev)](LICENSE)
[![OpenSSF Scorecard](https://api.scorecard.dev/projects/github.com/SemRels/publisher-pubdev/badge)](https://scorecard.dev/viewer/?uri=github.com/SemRels/publisher-pubdev)
[![REUSE status](https://api.reuse.software/badge/github.com/SemRels/publisher-pubdev)](https://api.reuse.software/info/github.com/SemRels/publisher-pubdev)

Publishes a Dart or Flutter package with `dart pub publish --force`.
Authenticate Dart in advance using the supported pub.dev or hosted-registry
mechanism; the plugin does not accept or log credentials.

This plugin is distributed as the standalone Go binary
`semrel-plugin-publisher-pubdev`. Semrel executes the binary as a subprocess,
provides plugin configuration through `SEMREL_PLUGIN_*` environment variables,
provides release context through `SEMREL_*` environment variables, reads
standard output, and treats exit code `0` as success and any non-zero exit code
as failure. Install the binary in `~/.semrel/plugins/` or anywhere on your
`$PATH`.

## Installation

```sh
semrel plugin install @semrel/publisher-pubdev
```

This installs the binary from the registry and records its checksums in
`.semrel.lock`. See the [plugin documentation] for configuration, prerequisites,
and dry-run behavior.

### Binary

```bash
go install github.com/SemRels/publisher-pubdev/cmd/plugin@latest
```

### Docker

Pre-built, multi-platform images (linux/amd64, linux/arm64) are published to the
GitHub Container Registry on every release:

```bash
docker pull ghcr.io/semrels/publisher-pubdev:latest
```

Images are signed with [cosign](https://github.com/sigstore/cosign) and include
a full SBOM attestation. Verify the signature:

```bash
cosign verify ghcr.io/semrels/publisher-pubdev:latest \
  --certificate-identity-regexp 'https://github.com/SemRels/publisher-pubdev/.github/workflows/container.yml.*' \
  --certificate-oidc-issuer https://token.actions.githubusercontent.com
```

The image is distroless and contains only the plugin binary, so it does not
include Dart. Use the native binary with Dart installed on `PATH`.

## Configuration

```yaml
plugins:
  - uses: "@semrel/publisher-pubdev"
    phase: release
    args:
      dir: .
```

## Options

Every option can be set as an entry under `args` in `.semrel.yaml`. semrel
passes each entry to the plugin as the environment variable shown in the table,
so you can also set that variable directly (for example in your CI environment)
instead of using `args`.

| Argument | Environment variable | Required | Description | Default |
| --- | --- | --- | --- | --- |
| `dir` | `SEMREL_PLUGIN_DIR` | Optional | Directory of the package; must contain `pubspec.yaml`. | `.` |

## `SEMREL_*` release context used

| Variable | Description |
| --- | --- |
| `SEMREL_VERSION` | Release version; a leading `v` is removed. |
| `SEMREL_NEXT_VERSION` | Used when `SEMREL_VERSION` is empty; a leading `v` is removed. |
| `SEMREL_DRY_RUN` | Boolean. When true, the plugin validates its inputs and prints the command instead of running it. An unparsable value is an error. |

## Behavior

The package's `pubspec.yaml` must have a name and a version matching the release
version. A package with `publish_to: none` is rejected. Dart performs the
remaining package and registry validation.

With `SEMREL_DRY_RUN=true` the plugin validates the manifest and prints the
command without invoking Dart or publishing.

## License

Apache-2.0

[plugin documentation]: https://www.semrel.io/plugins/publishers/publisher-pubdev/
