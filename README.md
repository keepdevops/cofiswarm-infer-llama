# cofiswarm-infer-llama

Go sidecar that exposes health and metadata for a llama.cpp OpenAI-compatible server (`llama-server`) over HTTP or the Cofiswarm NATS observer bus.

**Part of [Cofiswarm](https://keepdevops.github.io/cofiswarm-desktop/)** · Author: Bret Kuhne, Coficube LLC · License: [Apache-2.0](LICENSE)

## What it does

`cmd/cofiswarm-infer-llama` is a small process that sits beside an already-running `llama-server`. It does **not** load models or run inference itself.

In HTTP mode (default) it serves:

| Endpoint | Behavior |
|----------|----------|
| `GET /healthz` | Process liveness (`ok`) |
| `GET /v1/info` | JSON metadata: `engine`, `server`, `available`, optional `error`, `schema_version` |

`available` is a live probe: `GET {server}/v1/models` must return 2xx within 3 seconds.

In bus mode (`-bus`) it connects to NATS via `cofiswarm-observer-sdk`, announces as component `infer-llama`, and serves:

- `swarm.observer.infer.llama.health` — process liveness (`status: ok`)
- `swarm.observer.infer.llama.info` — same payload shape as `/v1/info`

HTTP mode can optionally publish carrier presence through `cofiswarm-zmq-bridge` when `COFISWARM_BRIDGE_URL` is set (default off).

Separately, `deploy/entrypoint.sh` is a launcher script that `exec`s `llama-server` from env vars (model path, port, parallel slots, etc.). The Go sidecar and that script are complementary pieces, not one binary.

## How it fits in Cofiswarm

Cofiswarm’s Go repos are self-supporting modules of a larger Go application. This module is the **llama.cpp** engine face for the observer control plane: other components learn whether a llama server is up and which URL to use, without talking to `llama-server` themselves.

It depends on [`cofiswarm-observer-sdk`](https://github.com/keepdevops/cofiswarm-observer-sdk) for NATS service-component wiring and optional HTTP bridge presence.

## Requirements

- Go **1.25.0** or newer (see `go.mod`)
- Network access to download module deps (`github.com/keepdevops/cofiswarm-observer-sdk` and NATS client libs)
- For HTTP mode: a free listen address (`-listen` / `COFISWARM_INFER_LISTEN`)
- For bus mode: a reachable NATS server (`-nats`, default `nats://127.0.0.1:4222`)
- For a meaningful `available: true`: a running OpenAI-compatible llama server answering `GET /v1/models`
- For `deploy/entrypoint.sh`: a `llama-server` binary (`MATRIX_LLAMA_SERVER`) and a GGUF at `COFISWARM_INFER_MODEL_PATH`

## Install / build

```bash
git clone https://github.com/keepdevops/cofiswarm-infer-llama.git
cd cofiswarm-infer-llama

go test ./...
go build -o cofiswarm-infer-llama ./cmd/cofiswarm-infer-llama
# or: go install ./cmd/cofiswarm-infer-llama
```

Layout smoke test (directory skeleton only):

```bash
make test
# same as: ./test/scripts/assert-layout.sh infer-llama
```

### Docker (Go sidecar only)

`deploy/Dockerfile` is a multi-stage image for the Go sidecar. It does **not** install `llama-server` or ship models; keep `deploy/entrypoint.sh` for launching `llama-server` on a host (or separate image) that already has the binary and a GGUF.

```bash
docker build -f deploy/Dockerfile -t cofiswarm-infer-llama .
docker run --rm -p 9089:9089 cofiswarm-infer-llama
curl -sS http://127.0.0.1:9089/healthz   # -> ok
```

The image defaults `COFISWARM_INFER_LISTEN=:9089`, exposes port `9089`, runs as non-root, and defines a `HEALTHCHECK` against `/healthz`. Override listen or llama URL as needed:

```bash
docker run --rm -p 9089:9089 \
  -e COFISWARM_LLAMA_SERVER_URL=http://host.docker.internal:8080 \
  cofiswarm-infer-llama
```

## Usage

HTTP mode requires an explicit listen address (no default port — older fixed ports collided with model servers):

```bash
./cofiswarm-infer-llama -listen :9089
# or
COFISWARM_INFER_LISTEN=:9089 ./cofiswarm-infer-llama
```

Point the sidecar at a llama server (full URL wins; otherwise `http://127.0.0.1:$COFISWARM_INFER_PORT` with default port `8080`):

```bash
COFISWARM_LLAMA_SERVER_URL=http://127.0.0.1:8080 ./cofiswarm-infer-llama -listen :9089
```

Check endpoints:

```bash
curl -sS http://127.0.0.1:9089/healthz
curl -sS http://127.0.0.1:9089/v1/info
```

Example `/v1/info` when the engine is down:

```json
{"schema_version":"1.0.0","ok":true,"error":"…connection refused…","engine":"llama","server":"http://127.0.0.1:1","available":false}
```

Example when `GET /v1/models` succeeds:

```json
{"schema_version":"1.0.0","ok":true,"engine":"llama","server":"http://127.0.0.1:18080","available":true}
```

Bus mode:

```bash
./cofiswarm-infer-llama -bus -nats nats://127.0.0.1:4222
```

Capability requests must be JSON (empty body is rejected by the observer SDK). A minimal request body is `{}`.

Without `-listen` / `COFISWARM_INFER_LISTEN` in HTTP mode the process exits:

```text
infer-llama: set -listen or COFISWARM_INFER_LISTEN
```

## Configuration

### Go sidecar (`cmd/cofiswarm-infer-llama`)

| Name / flag | Role |
|-------------|------|
| `-listen` / `COFISWARM_INFER_LISTEN` | HTTP listen address (required in HTTP mode), e.g. `:9089` |
| `-bus` | Use NATS observer bus instead of HTTP |
| `-nats` | NATS URL (bus mode; default `nats://127.0.0.1:4222`) |
| `COFISWARM_LLAMA_SERVER_URL` | Base URL of the llama server (preferred) |
| `COFISWARM_INFER_PORT` | Port used when `COFISWARM_LLAMA_SERVER_URL` is unset (default `8080`) |
| `COFISWARM_BRIDGE_URL` | Optional zmq-bridge base URL for carrier presence (HTTP mode; blank = no-op) |

The Go binary does **not** read config files, XDG paths, or the profile `.env` files under `test/standalone/`.

### `deploy/entrypoint.sh` (llama-server launcher)

Uses variables such as `COFISWARM_INFER_MODEL_PATH`, `MATRIX_LLAMA_SERVER`, `COFISWARM_INFER_HOST`, `COFISWARM_INFER_PORT`, `COFISWARM_INFER_PARALLEL`, `COFISWARM_INFER_CTX_CAP`, `COFISWARM_INFER_CONTEXT`, `COFISWARM_INFER_GPU_LAYERS`, `COFISWARM_INFER_FLASH_ATTN`, and `MATRIX_SLOTS_DIR`. See `configs/infer-llama.env.example` and the profile samples under `test/standalone/config/cofiswarm/infer-llama/`.

## Status / limitations

Verified in this environment: `go test ./...`, `go build` / `go install`, `make test`, HTTP `/healthz` + `/v1/info` (available and unavailable engine), bus mode against a local NATS server with JSON `{}` requests, and `docker build` / `docker run` of the sidecar image with `curl` to `/healthz`.

Honest gaps:

- **Not an inference server.** Token generation still requires a separate `llama-server` (or equivalent) process.
- **Docker image is sidecar-only.** `deploy/Dockerfile` builds `cmd/cofiswarm-infer-llama`; it does not bundle `llama-server`, GGUF models, or `deploy/entrypoint.sh`.
- **`scripts/llama.sh`** is a macOS Apple Silicon (Metal) helper to clone/build llama.cpp. It is not wired into `make` and was not runnable on Linux here (`xcrun` / Metal).
- **`deploy/entrypoint.sh`** was syntax-checked and confirmed to require `COFISWARM_INFER_MODEL_PATH` and `MATRIX_LLAMA_SERVER`; a full `llama-server` launch was not exercised (no binary/model in this environment).
- **`spec/spawn_args.h.reference`** is a C++ reference snippet for spawn argument construction elsewhere; it is not compiled in this Go module.
- Profile `.env` files under `test/standalone/` are fixtures for the XDG-shaped layout tests / launcher samples, not runtime config for the Go sidecar.

## License

Apache License 2.0. See [LICENSE](LICENSE). Copyright 2026 Bret Kuhne, Coficube LLC.
