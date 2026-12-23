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
`semrel-plugin-publisher-pubdev`. semrel starts it as a gRPC plugin and calls
its `PublisherPlugin.Publish` RPC (see [Protocol](#protocol)). Install the
binary in `~/.semrel/plugins/` or anywhere on your `$PATH`.

## Protocol

This plugin speaks only the semrel gRPC plugin protocol
([ADR-001](https://github.com/SemRels/semrel/blob/main/docs/adr/ADR-001-grpc-plugin-transport.md),
hashicorp/go-plugin). It requires a semrel core with gRPC plugin support
([SemRels/semrel#432](https://github.com/SemRels/semrel/pull/432)). The legacy
env/stdout/exit-code protocol is no longer supported: running the binary
directly only answers `--version` and `--info`; otherwise it prints a hint and
exits with code 2.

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
passes `args` to the plugin in the gRPC release context. You can also set the
environment variable shown in the table (for example in your CI environment)
instead of using `args`; an entry in `args` takes precedence.

| Argument | Environment variable | Required | Description | Default |
| --- | --- | --- | --- | --- |
| `dir` | `SEMREL_PLUGIN_DIR` | Optional | Directory of the package; must contain `pubspec.yaml`. | `.` |

## Release context used

The plugin reads these fields of the gRPC release context:

| Field | Description |
| --- | --- |
| `version` | Release version; a leading `v` is removed. |
| `next_version` | Used when `version` is empty; a leading `v` is removed. |
| `dry_run` | When true, the plugin validates its inputs and reports the command instead of running it. |

## Behavior

The package's `pubspec.yaml` must have a name and a version matching the release
version. A package with `publish_to: none` is rejected. Dart performs the
remaining package and registry validation.

In a dry run (`semrel release --dry-run`) the plugin validates the manifest
and reports the command without invoking Dart or publishing. After a
publication the `Publish` response lists the package as
`<absolute-dir>@<version>`.

## Testing

Call the plugin through semrel instead of running the binary directly:

```sh
semrel plugin call ./bin/plugin --phase release --version 1.2.3 --arg dir=. --dry-run
```

## License

Apache-2.0

[plugin documentation]: https://www.semrel.io/plugins/publishers/publisher-pubdev/
