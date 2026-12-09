# 钉死 sdk-go commit，重建可复现；升SDK 时手动改这里（可顺手看 main 上新 provider）
ARG SDK_REF=59ac7f294e9c5b7fac400c5adbc3777a36cff5a4

FROM golang:1.27-alpine@sha256:cf2fc05a29c7c40e7e14c6528ed5ca016d2b82daa1104c8004d9679589c7ed4d AS server-builder
ARG SDK_REF
RUN apk add --no-cache git \
    && git clone https://github.com/metatube-community/metatube-sdk-go /src \
    && cd /src && git checkout ${SDK_REF}
WORKDIR /src
# -tags experimental：AVBASE / av-league / madouqu / theporndb 只在 experimental
# build tag 下注册（engine/register_exp.go），官方镜像不带，所以线上
# /v1/movies/AVBASE/... 一律 provider not found。
RUN CGO_ENABLED=0 go build -ldflags '-w -s' -tags experimental -trimpath \
    -o /metatube-server ./cmd/server

FROM litestream/litestream:0.5@sha256:d079dc4d93507f3ac8c7b6a34ede85433056002eacc463f401dc5624e7fff25c AS builder

FROM alpine:latest@sha256:69447917796609cfd4bc55d0e4989e311549510ca3c5ee4eb768e25dce5f78bc
RUN apk add --no-cache tini ca-certificates tzdata

COPY --from=server-builder /metatube-server /metatube-server
COPY --from=builder /usr/local/bin/litestream /usr/local/bin/litestream

# create folder for litestream
RUN mkdir -p /data

COPY entrypoint.sh /entrypoint.sh
COPY litestream.yml /etc/litestream.yml
RUN chmod +x /entrypoint.sh

# tini 当 PID 1：litestream 只管自己的子进程，容器内孤儿进程（如 healthcheck
# 被 reparent 到 PID 1）无人回收会堆积成僵尸。tini 作为 init 负责 reap。
ENTRYPOINT ["/sbin/tini", "--", "/entrypoint.sh"]
