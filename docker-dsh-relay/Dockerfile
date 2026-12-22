# dsh-go gateway relay (dsh-go-relay/1), synced from
# ccch1mneyyy/dsh-Go services/gateway-relay at 6887ed0eb319a85e6316b33834aa3fe3e88939b0.
FROM node:22-alpine@sha256:83d923b3c7447fd998cbada9d918d67f64efc7375a104f4ce681f0e8cd496400

WORKDIR /app

COPY package.json ./
COPY bin ./bin
COPY src ./src

ENV HOST=0.0.0.0 \
    PORT=8787 \
    BASE_PATH=/

EXPOSE 8787

USER node

HEALTHCHECK --interval=30s --timeout=3s --start-period=5s --retries=3 \
  CMD node -e "const r=(process.env.BASE_PATH||'').trim().replace(/^\/+|\/+$/g,'');const b=r?'/'+r:'';fetch('http://127.0.0.1:'+(process.env.PORT||8787)+b+'/healthz').then(x=>process.exit(x.ok?0:1)).catch(()=>process.exit(1))"

CMD ["node", "bin/dsh-go-relay.js"]
