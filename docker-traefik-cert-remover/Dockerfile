FROM python:3.15-slim-bookworm@sha256:d774b04182cb28e408cc2857045ca7de23fcd4e813e901ea7c7038c0f43c8017

# tini 作为 init 进程，确保信号（SIGTERM）能正确传递给子进程，容器可以干净退出
RUN apt-get update && apt-get install -y --no-install-recommends tini \
    && rm -rf /var/lib/apt/lists/* \
    && pip install --no-cache-dir cryptography

COPY cleanup_certs.py /cleanup_certs.py

ENTRYPOINT ["/usr/bin/tini", "--", "python3", "/cleanup_certs.py"]
CMD ["/data/acme.json"]
