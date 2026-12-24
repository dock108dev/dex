FROM python:3.15-slim-trixie@sha256:08a4c22c92b79ec821a7ad49768480039ee5b7accac3955228e75366e30abc8e AS base
WORKDIR /app

FROM base AS build
# The security-patched Pillow source needs native codecs and a C++ compiler.
RUN apt-get update && apt-get install -y --no-install-recommends \
    g++ libjpeg-dev zlib1g-dev libwebp-dev libfreetype-dev && rm -rf /var/lib/apt/lists/*
RUN pip install --no-cache-dir uv==0.9.10
COPY pyproject.toml uv.lock ./
COPY src ./src
COPY config/catalog-imports ./config/catalog-imports
COPY config/sealed/2026-10-04 ./config/sealed/2026-10-04
COPY config/sealed/2026-10-04-151/package.json ./config/sealed/2026-10-04-151/package.json
COPY config/sealed/2026-10-05-det1-e1c/package.json ./config/sealed/2026-10-05-det1-e1c/package.json
COPY config/catalog-pipeline ./config/catalog-pipeline
RUN uv sync --locked --no-dev --no-editable

FROM base
RUN apt-get update && apt-get install -y --no-install-recommends \
    postgresql-client ca-certificates libjpeg62-turbo zlib1g libwebp7 libwebpdemux2 libwebpmux3 libfreetype6 \
    && rm -rf /var/lib/apt/lists/* && useradd --uid 10001 --create-home dex
COPY --from=build /app /app
USER dex
ENV DEX_PROFILE=staging PYTHONUNBUFFERED=1
CMD ["/app/.venv/bin/python", "-m", "pokemon_hunter.beta.deployment", "web"]
