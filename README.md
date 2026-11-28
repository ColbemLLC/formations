<p align="center">
  <img src="https://raw.githubusercontent.com/ColbemLLC/.github/main/profile/banner-dark.png" alt="Colbe" width="100%" />
</p>

<p align="center">
  <a href="https://github.com/ColbemLLC/formations/stargazers"><img src="https://img.shields.io/github/stars/ColbemLLC/formations?style=flat-square" alt="Stars" /></a>
  <a href="https://github.com/ColbemLLC/formations/network/members"><img src="https://img.shields.io/github/forks/ColbemLLC/formations?style=flat-square" alt="Forks" /></a>
  <a href="https://github.com/ColbemLLC/formations/pulls"><img src="https://img.shields.io/github/issues-pr/ColbemLLC/formations?style=flat-square" alt="Pull Requests" /></a>
  <a href="https://github.com/ColbemLLC/formations/issues"><img src="https://img.shields.io/github/issues/ColbemLLC/formations?style=flat-square" alt="Issues" /></a>
  <a href="https://github.com/ColbemLLC/formations/blob/main/LICENSE"><img src="https://img.shields.io/github/license/ColbemLLC/formations?style=flat-square" alt="License" /></a>
</p>

<p align="center">
  <a href="https://colbe.cc">Website</a> ·
  <a href="https://status.colbe.cc">Status</a> ·
  <a href="https://github.com/ColbemLLC/formations/issues">Issues</a>
</p>

## Colbem Backend

The services and libraries that power Colbe, a fork of [stoatchat/stoatchat](https://github.com/stoatchat/stoatchat).

| Crate              | Path                                               | Description                         |
| ------------------ | -------------------------------------------------- | ----------------------------------- |
| `core/config`      | [crates/core/config](crates/core/config)           | Core: Configuration                 |
| `core/database`    | [crates/core/database](crates/core/database)       | Core: Database Implementation       |
| `core/files`       | [crates/core/files](crates/core/files)             | Core: S3 and encryption subroutines |
| `core/models`      | [crates/core/models](crates/core/models)           | Core: API Models                    |
| `core/permissions` | [crates/core/permissions](crates/core/permissions) | Core: Permission Logic              |
| `core/presence`    | [crates/core/presence](crates/core/presence)       | Core: User Presence                 |
| `core/result`      | [crates/core/result](crates/core/result)           | Core: Result and Error types        |
| `core/coalesced`   | [crates/core/coalesced](crates/core/coalesced)     | Core: Coalescion service            |
| `delta`            | [crates/delta](crates/delta)                       | REST API server                     |
| `bonfire`          | [crates/bonfire](crates/bonfire)                   | WebSocket events server             |
| `services/january` | [crates/services/january](crates/services/january) | Proxy server                        |
| `services/gifbox`  | [crates/services/gifbox](crates/services/gifbox)   | Tenor proxy server                  |
| `services/autumn`  | [crates/services/autumn](crates/services/autumn)   | File server                         |
| `daemons/crond`    | [crates/daemons/crond](crates/daemons/crond)       | Timed data clean up daemon server   |
| `daemons/pushd`    | [crates/daemons/pushd](crates/daemons/pushd)       | Push notification daemon server     |

## Minimum Supported Rust Version

Rust 1.86.0 or higher.

## Development Guide

See the upstream [technical documentation](https://developers.stoat.chat/) for background.

Install:

- mise
- Docker
- Git
- mold (optional, faster compilation)

> **Flake** is available for Nix users! Run `nix develop` to enter the dev shell.

The development environment uses these ports:

| Service                   |      Port      |
| ------------------------- | :------------: |
| MongoDB                   |     27017      |
| Redis                     |      6379      |
| MinIO                     |     14009      |
| Maildev                   | 14025<br>14080 |
| Colbe Web App             |      5173      |
| RabbitMQ                  | 5672<br>15672  |
| Grafana LGTM (OTLP)       | 13000<br>4318  |
| LiveKit server            |      7880      |
| `crates/delta`            |     14702      |
| `crates/bonfire`          |     14703      |
| `crates/services/autumn`  |     14704      |
| `crates/services/january` |     14705      |
| `crates/services/gifbox`  |     14706      |

Clone and build:

```bash
git clone https://github.com/ColbemLLC/formations colbem-backend
cd colbem-backend
mise install
mise build
```

> [!TIP]
> Override `BUILDER` in your `.env` to build with mold:
>
> ```bash
> # .env
> BUILDER = "mold --run cargo"
> ```

A default `Revolt.toml` suited for development is included. To change anything, create a `Revolt.overrides.toml` and set the variables you need.

> [!TIP]
> Use Sentry to catch unexpected service errors:
>
> ```toml
> # Revolt.overrides.toml
> [sentry]
> api = "https://abc@your.sentry/1"
> events = "https://abc@your.sentry/1"
> files = "https://abc@your.sentry/1"
> proxy = "https://abc@your.sentry/1"
> ```

> [!TIP]
> If you have port conflicts on common services:
>
> ```yaml
> # compose.override.yml
> services:
>   redis:
>     ports: !override
>       - "14079:6379"
>
>   database:
>     ports: !override
>       - "14017:27017"
>
>   rabbit:
>     ports: !override
>       - "14072:5672"
>       - "14672:15672"
>
>   otel-lgtm:
>     ports: !override
>       - "13000:3000"
>       - "14318:4318"
> ```
>
> With the matching configuration:
>
> ```toml
> #     Revolt.overrides.toml
> # and Revolt.test-overrides.toml
> [database]
> mongodb = "mongodb://127.0.0.1:14017/?directConnection=true"
> redis = "redis://127.0.0.1:14079/"
>
> [rabbit]
> port = 14072
> ```
>
> And the OTLP endpoint:
>
> ```bash
> # .env
> OTEL_EXPORTER_OTLP_ENDPOINT = "http://localhost:14318"
> ```

Then continue:

```bash
cp livekit.example.yml livekit.yml

mise start
```

Start a web client in another terminal:

```bash
git clone --recursive https://github.com/ColbemLLC/for-web colbem-web
cd colbem-web
# see colbem-web/README.md for startup, creating an account and logging in
```

When signing up, open http://localhost:14080 for confirmation and password reset emails.

To stop all services, press Ctrl+C in the terminal running `mise start`, then run `mise docker:stop`.

## Environment Variables

This list is non-exhaustive.

| Variable                              | Default                 | Purpose                                                               |
| ------------------------------------- | ----------------------- | --------------------------------------------------------------------- |
| `RUST_LOG`                            | `info`                  | Log filter, e.g. `info,revolt_autumn=debug`                           |
| `OTEL_EXPORTER_OTLP_LOGS_ENDPOINT`    |                         | OTLP/HTTP endpoint for logs                                           |
| `OTEL_EXPORTER_OTLP_TRACES_ENDPOINT`  |                         | OTLP/HTTP endpoint for traces                                         |
| `OTEL_EXPORTER_OTLP_METRICS_ENDPOINT` |                         | OTLP/HTTP endpoint for metrics                                        |
| `OTEL_EXPORTER_OTLP_ENDPOINT`         | `http://localhost:4318` | Base URL for a single collector; appends `/v1/{logs,traces,metrics}`  |
| `OTEL_RESOURCE_ATTRIBUTES`            |                         | Extra resource attributes, e.g. `deployment.environment.name=staging` |
| `OTEL_TRACES_SAMPLER`                 | `parentbased_always_on` | Trace sampler, e.g. `parentbased_traceidratio`                        |
| `OTEL_TRACES_SAMPLER_ARG`             | `1.0`                   | Sampling ratio, e.g. `0.1`                                            |

## Deployment Guide

Tag and push a new release:

```bash
just release
```

Then create a changelog on [GitHub releases](https://github.com/ColbemLLC/formations/releases/new).

## Testing

Start the required services:

```sh
docker compose up -d
```

Then run the tests for each database:

```sh
TEST_DB=REFERENCE cargo nextest run
TEST_DB=MONGODB cargo nextest run
```

## License

Licensed under the [GNU Affero General Public License v3.0](https://github.com/ColbemLLC/formations/blob/main/LICENSE). Individual crates may supply their own licenses.
