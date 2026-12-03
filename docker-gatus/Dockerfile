# Build arguments for metadata
ARG VERSION="v5.38.0@sha256:085ed63da963728965d00a3c78aa6167e3bf135218485b893201758e079e8415"

# Stage 1: Get Litestream binary
FROM litestream/litestream:0.5@sha256:d079dc4d93507f3ac8c7b6a34ede85433056002eacc463f401dc5624e7fff25c AS litestream

# Stage 2: Official gatus image (scratch-based, only the static binary + CA certs)
FROM ghcr.io/twin/gatus:${VERSION} AS gatus

# Stage 3: Rebuild on debian-slim (official scratch image has no shell for the
# entrypoint script), carrying the static gatus binary and litestream.
FROM debian:bookworm-slim@sha256:e67eeead736ff7bbe258ef088bff683635c561b1fcfefad0806c1df4ab49ce0e

# CA certificates for TLS (gatus monitoring requests + litestream S3 replication)
# wget is used by the deployment-side healthcheck
# tini 当 PID 1：litestream 只管自己的子进程，容器内孤儿进程（如 healthcheck
# 被 reparent 到 PID 1）无人回收会堆积成僵尸。tini 作为 init 负责 reap。
RUN apt-get update && apt-get install -y --no-install-recommends ca-certificates wget tini \
    && rm -rf /var/lib/apt/lists/*

# Static gatus binary (web UI is embedded in the binary)
COPY --from=gatus /gatus /gatus

# Install Litestream binary from builder stage
COPY --from=litestream /usr/local/bin/litestream /usr/local/bin/litestream

# Create folders for litestream data and gatus config
RUN mkdir -p /data /config

# Copy Litestream configuration, default Gatus config and custom entrypoint
COPY config.yaml /config/config.yaml
COPY litestream.yml /etc/litestream.yml
COPY entrypoint.sh /entrypoint.sh
RUN chmod +x /entrypoint.sh

ENV GATUS_CONFIG_PATH="/config/config.yaml" \
    GATUS_LOG_LEVEL="INFO" \
    PORT="8080"

EXPOSE 8080

# Use custom entrypoint that handles database restore and replication
ENTRYPOINT ["/usr/bin/tini", "--", "/entrypoint.sh"]
