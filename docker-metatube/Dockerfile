# dev 跟踪上游 main（含 #378 JavBus dv cookie 修复）；官方镜像不带 -tags experimental，
# 因此 AVBASE / AV-LEAGUE / MadouQu / ThePornDB 不可用。
FROM ghcr.io/metatube-community/metatube-server:dev@sha256:b47804d784af86372bc76565c45ae648cdd7167fce201e248d01df3ffbe646e6 AS metatube

FROM litestream/litestream:0.5@sha256:9993c02646f520be09e2c806b02abd96cd71fa44cfd8b281841d99202373b833 AS builder

FROM alpine:latest@sha256:deacde40308b959536d03736c06b3d40e090189155a25fe244ec5c606cf9dc2e
RUN apk add --no-cache tini ca-certificates tzdata

COPY --from=metatube /metatube-server /metatube-server
COPY --from=builder /usr/local/bin/litestream /usr/local/bin/litestream

# create folder for litestream
RUN mkdir -p /data

COPY entrypoint.sh /entrypoint.sh
COPY litestream.yml /etc/litestream.yml
RUN chmod +x /entrypoint.sh

# tini 当 PID 1：litestream 只管自己的子进程，容器内孤儿进程（如 healthcheck
# 被 reparent 到 PID 1）无人回收会堆积成僵尸。tini 作为 init 负责 reap。
ENTRYPOINT ["/sbin/tini", "--", "/entrypoint.sh"]
