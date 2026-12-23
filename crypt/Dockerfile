FROM alpine:3.25.1@sha256:deacde40308b959536d03736c06b3d40e090189155a25fe244ec5c606cf9dc2e

HEALTHCHECK NONE

ENTRYPOINT []

ARG USER_NAME=default
ARG USER_HOME=/home/default
ARG USER_ID=1000
ARG USER_GECOS=Default

SHELL ["/bin/ash", "-euo", "pipefail", "-c"]

RUN apk upgrade --no-cache \
    && apk add --no-cache \
    age=1.4.0-r0 \
    coreutils=9.11-r3 \
    curl=8.24.0-r0 \
    fscryptctl=1.3.0-r0 \
    git=2.56.1-r0 \
    gnupg=2.5.22-r0 \
    jose=15-r0 \
    openssl=3.5.10-r0 \
    py3-pip=26.2.1-r1 \
    python3=3.14.11-r0 \
    xmlsec=1.3.11-r0 \
    && apk cache --no-cache clean \
    && rm -rf /var/cache/apk/*

RUN adduser \
  --home "${USER_HOME}" \
  --uid "${USER_ID}" \
  --gecos "${USER_GECOS}" \
  --disabled-password \
  "${USER_NAME}"

USER "${USER_NAME}"

ENV HOME="${USER_HOME}"

WORKDIR "${HOME}"
