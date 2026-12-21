# Bazarr+ (https://github.com/LavX/bazarr, GPLv3) built from the commit of a release tag.
#
# Upstream's Dockerfile expects the frontend to be built beforehand by its CI, and copies
# everything else from the build context. Here the source is fetched by commit and the
# frontend is built in its own stage; the stages after that follow upstream's Dockerfile
# at BAZARR_REF, with `COPY --from=src` in place of copies from the context. When moving
# BAZARR_REF, diff upstream's Dockerfile between the two commits and carry the changes over.
# v2.8.2
ARG BAZARR_REF=f753c3e3a77dabed373392ac5489067a0422ec20
# shown in System Status, and the host version the provider seeds are checked against;
# upstream stamps the tag without its "v"
ARG BAZARR_VERSION=2.8.2
# the commit's date, so a rebuild of the same commit gets the same stamp
ARG BUILD_DATE=2026-12-17T12:53:56Z
ARG ALASS_CLI_VERSION=2.0.0
ARG CARGO_AUDITABLE_VERSION=0.7.8

# =============================================================================
# Source, with the submodules (translator, binaries, provider catalog)
# =============================================================================
FROM alpine:3.23 AS src
ARG BAZARR_REF
RUN apk add --no-cache git
RUN git init -q /src \
    && git -C /src remote add origin https://github.com/LavX/bazarr.git \
    && git -C /src fetch -q --depth 1 origin "${BAZARR_REF}" \
    && git -C /src checkout -q FETCH_HEAD \
    && git -C /src submodule update -q --init --recursive --depth 1 \
    && rm -rf /src/.git

# =============================================================================
# Frontend (upstream builds it in CI: pnpm from corepack, node from .nvmrc)
# =============================================================================
FROM node:24-trixie-slim AS frontend
ENV CI=true COREPACK_ENABLE_DOWNLOAD_PROMPT=0
COPY --from=src /src/frontend /frontend
WORKDIR /frontend
RUN corepack enable \
    && pnpm install --frozen-lockfile \
    && pnpm run build

# =============================================================================
# Python dependencies
# =============================================================================
FROM python:3.15-slim-trixie AS python-builder

RUN apt-get update && apt-get install -y --no-install-recommends \
    build-essential \
    git \
    libffi-dev \
    libpq-dev \
    libxml2-dev \
    libxslt1-dev \
    && rm -rf /var/lib/apt/lists/*

WORKDIR /app
COPY --from=src /src/requirements.txt /src/postgres-requirements.txt ./
RUN --mount=type=cache,target=/root/.cache/pip \
    pip install --prefix=/install --ignore-installed "setuptools>=82.0.1" --only-binary :all: \
    && pip install --prefix=/install -r requirements.txt -r postgres-requirements.txt \
    && pip install --prefix=/install --no-deps --only-binary :all: signalrcore==1.0.2

# =============================================================================
# ALASS CLI
# =============================================================================
FROM rust:1.95-slim-trixie AS alass-builder
ARG ALASS_CLI_VERSION
ARG CARGO_AUDITABLE_VERSION

RUN apt-get update && apt-get install -y --no-install-recommends \
    build-essential \
    ca-certificates \
    pkg-config \
    && rm -rf /var/lib/apt/lists/*

RUN --mount=type=cache,target=/usr/local/cargo/registry \
    --mount=type=cache,target=/usr/local/cargo/git \
    cargo install cargo-auditable --version "${CARGO_AUDITABLE_VERSION}" --locked

# cargo-auditable embeds the crate dependency list in the binary, so SBOM scanners
# and `cargo audit bin` see what alass-cli is built from
RUN --mount=type=cache,target=/usr/local/cargo/registry \
    --mount=type=cache,target=/usr/local/cargo/git \
    cargo auditable install alass-cli --version "${ALASS_CLI_VERSION}" --locked

# =============================================================================
# Provider and plugin catalog snapshots, pinned and verified by docker/catalog-pin.lock.json
# and docker/plugin-catalog-pin.lock.json, with the runtime bundles and shared environments
# derived from them for the image's architecture
# =============================================================================
FROM python:3.15-slim-trixie AS catalog-floor

RUN apt-get update && apt-get install -y --no-install-recommends \
    ca-certificates \
    git \
    && rm -rf /var/lib/apt/lists/*

RUN --mount=type=cache,target=/root/.cache/pip \
    pip install "cryptography>=50.0.2" --only-binary :all:

COPY --from=src /src/scripts/release/catalog_floor.py /opt/catalog_floor.py
COPY --from=src /src/bazarr/provider_hub/signing.py /src/bazarr/provider_hub/signing_roots.py /opt/provider_hub/
COPY --from=src /src/bazarr/provider_hub/__init__.py /src/bazarr/provider_hub/bundle.py /src/bazarr/provider_hub/bundled_wheels.py \
     /src/bazarr/provider_hub/compatibility.py /src/bazarr/provider_hub/manifest.py /src/bazarr/provider_hub/migration.py /src/bazarr/provider_hub/plugin_manifest.py \
     /src/bazarr/provider_hub/revocation.py /src/bazarr/provider_hub/seed.py /src/bazarr/provider_hub/service_spec.py /src/bazarr/provider_hub/settings_schema.py \
     /src/bazarr/provider_hub/venv.py /src/bazarr/provider_hub/versions.py /opt/provider_hub/
COPY --from=src /src/bazarr/provider_hub/kinds/__init__.py /src/bazarr/provider_hub/kinds/service.py \
     /src/bazarr/provider_hub/kinds/subtitle_provider.py /src/bazarr/provider_hub/kinds/transcriber.py \
     /src/bazarr/provider_hub/kinds/translator.py /opt/provider_hub/kinds/
COPY --from=src /src/bazarr/provider_hub/sdk_dist /opt/provider_hub/sdk_dist
COPY --from=src /src/docker/catalog-pin.lock.json /opt/catalog-pin.lock.json
COPY --from=src /src/docker/plugin-catalog-pin.lock.json /opt/plugin-catalog-pin.lock.json

RUN python -I /opt/catalog_floor.py build \
        --lock /opt/catalog-pin.lock.json \
        --signing-dir /opt/provider_hub \
        --dest /app/bazarr/catalog_floor \
        --runtime-seed \
        --expect-root-owner \
    && python -I /opt/catalog_floor.py build \
        --lock /opt/plugin-catalog-pin.lock.json \
        --signing-dir /opt/provider_hub \
        --dest /app/bazarr/plugin_catalog_floor \
        --runtime-seed \
        --expect-root-owner

# =============================================================================
# Image
# =============================================================================
FROM python:3.15-slim-trixie AS production

ARG BAZARR_REF
ARG BAZARR_VERSION
ARG BUILD_DATE

LABEL org.opencontainers.image.title="Bazarr+" \
      org.opencontainers.image.version="${BAZARR_VERSION}" \
      org.opencontainers.image.created="${BUILD_DATE}" \
      org.opencontainers.image.revision="${BAZARR_REF}" \
      org.opencontainers.image.source="https://github.com/LavX/bazarr" \
      org.opencontainers.image.licenses="GPL-3.0"

RUN --mount=type=cache,target=/var/cache/apt,sharing=locked \
    --mount=type=cache,target=/var/lib/apt,sharing=locked \
    apt-get update && apt-get install -y --no-install-recommends \
    ffmpeg \
    libxml2 \
    libxslt1.1 \
    libpq5 \
    mediainfo \
    p7zip-full \
    postgresql-client \
    unar \
    bash \
    util-linux \
    curl \
    && test -x /usr/bin/setpriv \
    && mkdir -p /config /defaults \
    && groupadd -g 1000 bazarr \
    && useradd -u 1000 -g bazarr -d /config -s /bin/bash bazarr

COPY --from=python-builder /install /usr/local
COPY --from=alass-builder /usr/local/cargo/bin/alass-cli /usr/local/bin/alass-cli
RUN ln -s /usr/local/bin/alass-cli /usr/local/bin/alass

# fail piped RUN checks (such as apt-cache policy | sed) closed on pipe errors
SHELL ["/bin/bash", "-o", "pipefail", "-c"]

ARG TINI_VERSION=0.19.0-3
RUN --mount=type=cache,target=/var/cache/apt,sharing=locked \
    --mount=type=cache,target=/var/lib/apt,sharing=locked \
    apt-get update \
    && tini_re="$(printf '%s' "${TINI_VERSION}" | sed 's/\./\\./g')" \
    && tini_candidate="$(apt-cache policy tini | sed -n 's/^  Candidate: //p')" \
    && printf '%s\n' "${tini_candidate}" | grep -Eq "^${tini_re}(\+b[0-9]+)?\$" \
    && apt-get install -y --no-install-recommends "tini=${tini_candidate}" \
    && test -x /usr/bin/tini \
    && /usr/bin/tini --version

COPY --from=src /src/docker/entrypoint.sh /entrypoint.sh
COPY --from=src /src/docker/supervisor.py /app/bazarr/docker/supervisor.py
RUN chmod +x /entrypoint.sh

WORKDIR /app/bazarr

COPY --from=src /src/custom_libs ./custom_libs
COPY --from=src /src/migrations ./migrations

# read-only snapshots: files 0444 (the shared environments' executables 0555), directories 0555
COPY --from=catalog-floor /app/bazarr/catalog_floor ./catalog_floor
COPY --from=catalog-floor /app/bazarr/plugin_catalog_floor ./plugin_catalog_floor
RUN chmod 0555 /app/bazarr/catalog_floor /app/bazarr/plugin_catalog_floor \
    && test -z "$(find /app/bazarr/catalog_floor ! -user root -print -quit)" \
    && test -z "$(find /app/bazarr/catalog_floor -type f ! -perm 0444 \
        \( ! -path '/app/bazarr/catalog_floor/runtime/shared_envs/*' -o ! -perm 0555 \) -print -quit)" \
    && test -z "$(find /app/bazarr/catalog_floor -type d ! -perm 0555 -print -quit)" \
    && test -z "$(find /app/bazarr/catalog_floor ! -type f ! -type d -print -quit)" \
    && test -f /app/bazarr/catalog_floor/catalog.json \
    && test -z "$(find /app/bazarr/plugin_catalog_floor ! -user root -print -quit)" \
    && test -z "$(find /app/bazarr/plugin_catalog_floor -type f ! -perm 0444 \
        \( ! -path '/app/bazarr/plugin_catalog_floor/runtime/shared_envs/*' -o ! -perm 0555 \) -print -quit)" \
    && test -z "$(find /app/bazarr/plugin_catalog_floor -type d ! -perm 0555 -print -quit)" \
    && test -z "$(find /app/bazarr/plugin_catalog_floor ! -type f ! -type d -print -quit)" \
    && test -f /app/bazarr/plugin_catalog_floor/catalog.json

COPY --from=src /src/bazarr.py ./
COPY --from=src /src/bazarr ./bazarr

# the seeds were built for this interpreter and this host version
RUN PYTHONPATH=/app/bazarr/bazarr python -B -c \
    'import sys; from pathlib import Path; from provider_hub.seed import check_image_interpreter; check_image_interpreter(Path("catalog_floor"), sys.argv[1]); check_image_interpreter(Path("plugin_catalog_floor"), sys.argv[1])' \
    "${BAZARR_VERSION}"

RUN echo "${BAZARR_VERSION}" > /app/bazarr/VERSION \
    && printf 'commit=%s\ndate=%s\n' "${BAZARR_REF}" "${BUILD_DATE}" > /app/bazarr/BUILD

COPY --from=src /src/package_info /app/bazarr/package_info
COPY --from=frontend /frontend/build ./frontend/build

# the application tree belongs to root; everything written at runtime lives under /config
RUN test -z "$(find /app \( ! -user root -o -perm /go=w \) -print -quit)"

ENV HOME="/config" \
    PYTHONDONTWRITEBYTECODE=1 \
    PYTHONUNBUFFERED=1 \
    MALLOC_ARENA_MAX=2

VOLUME /config
EXPOSE 6767

HEALTHCHECK --interval=30s --timeout=10s --start-period=30s --retries=3 \
    CMD port=$(cat /tmp/bazarr-supervisor.port 2>/dev/null || echo 6767); case "$port" in ""|*[!0-9]*) exit 1 ;; esac; curl -sf "http://localhost:$port/_supervisor/status" | grep -q '"running"' || exit 1

ENTRYPOINT ["/entrypoint.sh"]
CMD ["python", "docker/supervisor.py", "--no-update", "--config", "/config"]
