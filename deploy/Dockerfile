# Build and run the Go sidecar (cmd/cofiswarm-infer-llama).
# This image does NOT include llama-server; use deploy/entrypoint.sh on a host
# (or a separate image) that already has a llama-server binary and model.
#
# Build:  docker build -f deploy/Dockerfile -t cofiswarm-infer-llama .
# Run:    docker run --rm -p 9089:9089 cofiswarm-infer-llama
# Health: curl -sS http://127.0.0.1:9089/healthz

# --- build ---
FROM golang:1.25-bookworm AS build

WORKDIR /src

COPY go.mod go.sum ./
RUN go mod download

COPY cmd/ ./cmd/
COPY internal/ ./internal/

RUN CGO_ENABLED=0 GOOS=linux go build -trimpath -ldflags="-s -w" \
    -o /out/cofiswarm-infer-llama ./cmd/cofiswarm-infer-llama

# --- runtime ---
FROM debian:bookworm-slim

RUN apt-get update \
    && apt-get install -y --no-install-recommends ca-certificates curl \
    && rm -rf /var/lib/apt/lists/* \
    && groupadd --system --gid 65532 nonroot \
    && useradd --system --uid 65532 --gid nonroot --home-dir /nonexistent --shell /usr/sbin/nologin nonroot

COPY --from=build /out/cofiswarm-infer-llama /usr/local/bin/cofiswarm-infer-llama

# Sensible container default (host binary still requires an explicit listen address).
ENV COFISWARM_INFER_LISTEN=:9089
EXPOSE 9089

USER nonroot:nonroot

HEALTHCHECK --interval=30s --timeout=3s --start-period=5s --retries=3 \
    CMD curl -fsS http://127.0.0.1:9089/healthz || exit 1

ENTRYPOINT ["/usr/local/bin/cofiswarm-infer-llama"]
