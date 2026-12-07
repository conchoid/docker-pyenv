# Docker Images for pyenv

This repository contains Dockerfiles to install [pyenv](https://github.com/pyenv/pyenv) within docker containers. Pre-build images are available at [Docker Hub](https://hub.docker.com/r/conchoid/docker-pyenv/).

## Build a multi-architecture OCI image without Docker Engine

The Dockerfiles in the `3.13-trixie` and `3.13-bookworm` directories target both `linux/amd64` and `linux/arm64`. BuildKit selects the matching `git-lfs` binary using `TARGETARCH`. Run BuildKit with a containerd worker and QEMU/binfmt support enabled on the host, then build and export an OCI image archive with `buildctl`:

```sh
sudo buildctl --addr unix:///run/buildkit/buildkitd.sock build \
  --frontend dockerfile.v0 \
  --local context=. \
  --local dockerfile=. \
  --opt filename=3.13-trixie/Dockerfile \
  --opt platform=linux/amd64,linux/arm64 \
  --output type=oci,dest=pyenv-oci.tar,name=conchoid/docker-pyenv:v2.8.7-3-3.13.16-trixie
```

The result is an OCI image archive containing both platform manifests. Replace `filename` and the image name for another Dockerfile. To push directly, use BuildKit's registry output, for example `--output type=image,name=docker.io/conchoid/docker-pyenv:<tag>,push=true`.
