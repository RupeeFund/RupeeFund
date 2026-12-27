FROM node:26-bookworm-slim@sha256:91800df00693b328158b9ed5ed77eb28d63afdba500fed37789eed57dc17e214
LABEL org.opencontainers.image.source=https://github.com/RupeeFund/RupeeFund
ENV LANG=C.UTF-8
RUN apt-get update \
 && apt-get install -y --no-install-recommends ca-certificates curl git gnupg less openssh-client procps sudo \
 && rm -rf /var/lib/apt/lists/* \
 && echo 'node ALL=(root) NOPASSWD:ALL' > /etc/sudoers.d/node \
 && npm install -g pnpm@12.21.0 \
 && npm cache clean --force
USER node
