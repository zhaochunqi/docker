# docker-dsh-relay

DSH Go gateway blind relay (`dsh-go-relay/1`) packaged as a standalone image.

The source under `bin/`, `src/`, `test/` and `package.json` is copied from
[`ccch1mneyyy/dsh-Go`](https://github.com/ccch1mneyyy/dsh-Go) at
`services/gateway-relay` (commit `6887ed0eb319a85e6316b33834aa3fe3e88939b0`,
v2.3.0). The image is published as `ghcr.io/zhaochunqi/dsh-relay`; the
corresponding my-services target is `dsh-relay`.

The container listens on `8787`. Set `RELAY_TOKEN` to require a shared
access token on host registration and dial; leave it unset only for an
intentionally open relay. `BASE_PATH` and the optional STUN/TURN variables
use the upstream semantics.

Local smoke test:

```bash
docker build -t dsh-relay .
docker run --rm -p 8787:8787 -e RELAY_TOKEN=test dsh-relay
curl -s http://127.0.0.1:8787/healthz
```

The source is AGPL-3.0; see [LICENSE](./LICENSE).
