FROM node:26-bookworm-slim@sha256:0042e17d232a87a2cd485be1da7900fca4d10a4ad11b29e9285da1d2e54798c9
LABEL org.opencontainers.image.source=https://github.com/RupeeFund/RupeeFund
ENV LANG=C.UTF-8
RUN apt-get update \
 && apt-get install -y --no-install-recommends ca-certificates curl git gnupg less openssh-client procps sudo \
 && rm -rf /var/lib/apt/lists/* \
 && echo 'node ALL=(root) NOPASSWD:ALL' > /etc/sudoers.d/node \
 && npm install -g pnpm@12.21.0 \
 && npm cache clean --force
USER node
