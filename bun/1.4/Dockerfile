# =============================================================================
# BUN CI/CD BASE IMAGE — Bun 1.4
# =============================================================================
# Pre-baked CI image for Bun/TypeScript services. The directory tracks the 1.4
# minor; the base is pinned to an exact patch, as in bun-playwright/1.4. A
# floating 1.4-slim base defeats consumers who pin an immutable tag, and it goes
# stale unnoticed: CI only rebuilds this image when a file here changes, so the
# published image sat on Bun 1.4.0 while 1.4-slim moved to 1.4.5.
# Debian-slim base rather than alpine: esbuild/sharp native modules assume
# glibc — musl compatibility is not worth the size saving.
#
# Components:
#   bun 1.4.5                  — from official oven/bun image
#   git, openssh-client        — CI clone operations
#   curl, ca-certificates      — fetching + TLS
#   make                       — build orchestration used by CI projects
# =============================================================================

FROM mirror.gcr.io/oven/bun:1.4.5-slim

LABEL org.opencontainers.image.source="https://github.com/e2enetworks-oss/platform-images" \
      org.opencontainers.image.description="Bun 1.4.5 CI base image (git, ssh, curl, make)" \
      org.opencontainers.image.licenses="MIT"

USER root

# Install OS packages needed for CI (SSH clone, git operations)
RUN apt-get update -y && \
    apt-get install -y --no-install-recommends \
    git \
    openssh-client \
    curl \
    make \
    ca-certificates && \
    rm -rf /var/lib/apt/lists/*

# Set working directory
WORKDIR /app

# oven/bun ships a non-root "bun" user — use it
RUN mkdir -p /app && chown -R bun:bun /app
USER bun

# Verify all components
RUN bun --version && \
    git --version && \
    curl --version && \
    make --version
