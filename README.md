# platform-images

[![Build & Publish](https://github.com/e2enetworks-oss/platform-images/actions/workflows/build.yml/badge.svg?branch=main)](https://github.com/e2enetworks-oss/platform-images/actions/workflows/build.yml)
[![License: MIT](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE)
[![Platforms](https://img.shields.io/badge/platforms-linux%2Famd64%20%C2%B7%20linux%2Farm64-lightgrey.svg)](#consume-an-image)

[![rust](https://img.shields.io/badge/rust-1.100.1-orange.svg)](#images)
[![bun](https://img.shields.io/badge/bun-1.4.5-black.svg)](#images)
[![python](https://img.shields.io/badge/python-3.11%20%C2%B7%203.12%20%C2%B7%203.14-blue.svg)](#images)

CI base images for E2E Networks, published to GitHub Container Registry (GHCR)
under `ghcr.io/e2enetworks-oss/`. Every image is public and built for
`linux/amd64` and `linux/arm64`.

## Consume an image

Each image has a moving `latest` tag and an immutable `<sha7>` tag.
**Pin `<sha7>` in CI and Dockerfiles. Use `latest` only for local development.**

```dockerfile
FROM ghcr.io/e2enetworks-oss/python:3.14-<sha7>
```

To pin an image, replace `latest` with its `<sha7>`:

| Local development (moves) | CI and `FROM` (never changes) |
|---|---|
| `python:3.14-latest` | `python:3.14-<sha7>` |
| `bun:1.4-latest` | `bun:1.4-<sha7>` |
| `helm-vector:latest` | `helm-vector:<sha7>` |
| `rust:latest` | `rust:1.100.1-<sha7>`. Rust adds its version, from `rust/VERSION` |

- **Find `<sha7>`** on the image's package page, linked from [Images](#images).
  The version tagged `latest` also carries its `<sha7>` tag. It is the commit
  that last published that image, so it differs from image to image.
- **No login:** the images are public.
- **No `--platform`:** Docker pulls the `amd64` or `arm64` variant that matches
  the host.

## Images

| Image | Latest | Includes |
|---|---|---|
| Python 3.14 | [`python:3.14-latest`](https://github.com/e2enetworks-oss/platform-images/pkgs/container/python) | Python 3.14, uv, Ansible, Ruff, Pyright, Semgrep, pytest, native build headers, e2e-gpu wheels in `/opt/wheels` |
| Rust | [`rust:latest`](https://github.com/e2enetworks-oss/platform-images/pkgs/container/rust) | Rust, cargo-chef, grcov, sccache, cargo-audit, protobuf |
| Bun + Playwright | [`bun-playwright:1.4-latest`](https://github.com/e2enetworks-oss/platform-images/pkgs/container/bun-playwright) | Bun 1.4.5, Playwright 1.63.0 with Chromium, oxlint 1.96.0, Node, Git, SSH, curl, Make |
| Bun | [`bun:1.4-latest`](https://github.com/e2enetworks-oss/platform-images/pkgs/container/bun) | Bun 1.4.5, Git, SSH, curl, Make |
| Helm + Vector | [`helm-vector:latest`](https://github.com/e2enetworks-oss/platform-images/pkgs/container/helm-vector) | Helm, Vector, Bash, curl, OpenSSL |
| Python 3.11 | [`python:3.11-latest`](https://github.com/e2enetworks-oss/platform-images/pkgs/container/python) | Python 3.11, uv, pipenv, Ansible, Ruff, Pyright, Semgrep, pytest |
| Python 3.12 | [`python:3.12-latest`](https://github.com/e2enetworks-oss/platform-images/pkgs/container/python) | Python 3.12, uv, pipenv, Ansible, Ruff, Pyright, Semgrep, pytest, native build headers, e2e-gpu wheels in `/opt/wheels` |
| Python 3.14 distroless | [`python:3.14-distroless-latest`](https://github.com/e2enetworks-oss/platform-images/pkgs/container/python) | Runtime base, not for CI: Python 3.14 on distroless Debian 13, no shell or package manager, non-root (uid 65532) |

### How to publish

Change files in the image's directory, open a pull request, and merge it. CI
publishes the image on merge.

Check it locally first. These build for your machine's architecture only:

```sh
make build IMAGE=bun/1.4    # build one image
make test IMAGE=bun/1.4     # smoke-test it
make lint                   # lint Dockerfiles, workflows and shell
make test-unit              # run the unit tests
```

To republish without changing an image, for example after a CI fix, run the
workflow. It runs on `main`:

```sh
gh workflow run build.yml -f images=python/3.14     # one image
gh workflow run build.yml -f images=rust,bun/1.4    # several
gh workflow run build.yml -f images=all             # every image
```

`make push IMAGE=bun/1.4` builds both architectures on your machine and pushes
them. It skips the Gitleaks and Trivy checks CI runs, and moves `latest` to
whatever your checkout contains. It needs `gh auth login` with the
`write:packages` scope.

### What happens in CI

| Trigger | Builds | Publishes |
|---|---|---|
| Pull request | Changed images, both architectures | Nothing |
| Merge to `main` | Changed images, both architectures | The `<sha7>` tag, and moves `latest` |
| Manual run on `main` | The images named, or all | The `<sha7>` tag, and moves `latest` |
| Manual run on another branch | The images named, or all | Nothing |

- **An image changes only when a file under its directory changes.** Changes
  to the workflow, scripts or tests rebuild nothing. Republish with a manual
  run.
- **Gitleaks** scans the repository before anything builds.
- **Trivy** scans every build. It reports all Critical CVEs and fails the build
  when a fix is available.
- **No QEMU:** each architecture builds on its own native runner. A final job
  joins the two into one multi-arch image, and refuses to publish unless both
  architectures built.

### Add an image

1. Create `<name>/Dockerfile` or `<name>/<version>/Dockerfile`.
2. Add the directory to `IMAGES` in `make/build.mk`.
3. Add its smoke test to the `test` target.
4. Add a row to the [Images](#images) table.
5. Open a pull request. Merging to `main` builds and publishes it.

`IMAGES` is the single source of truth for CI path filters and build matrices.
