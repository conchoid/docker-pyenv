# Docker Hub: conchoid/docker-pyenv:v2.8.7-3-3.13.16-bookworm
# Multi-architecture image (linux/amd64, linux/arm64). Build with BuildKit, see README.md.
ARG TARGETARCH

# conchoid/debian publishes per-architecture tags; select the one matching the target platform.
FROM conchoid/debian:trixie-2-slim AS git-lfs-amd64
FROM conchoid/debian:trixie-2-slim-arm64 AS git-lfs-arm64
FROM git-lfs-${TARGETARCH} AS git-lfs

FROM python:3.13.16-bookworm

ENV PYENV_ROOT=/opt/pyenv
ENV PATH="$PYENV_ROOT/shims:$PYENV_ROOT/bin:$PATH"

RUN apt-get update \
    && apt-get upgrade -y \
    && apt-get install -y --allow-unauthenticated \
      gcc g++ make build-essential zlib1g-dev libbz2-dev \
      libreadline-dev libsqlite3-dev wget curl llvm libncurses5-dev libncursesw5-dev \
      xz-utils unixodbc-dev tk-dev libffi-dev liblzma-dev python3-openssl git connect-proxy gnupg \
      locales libssl-dev \
    && apt-get clean && rm -rf /var/lib/apt/lists/* \
    && localedef -i en_US -c -f UTF-8 -A /usr/share/locale/locale.alias en_US.UTF-8

COPY --from=git-lfs /usr/local/bin/git-lfs /usr/local/bin/git-lfs
RUN git lfs install

ENV LANG=en_US.UTF-8
ENV LANGUAGE=en_US:en
ENV LC_ALL=en_US.UTF-8
ENV ROCRO_PYTHON_PIP_VERSION="25.3"
ENV ROCRO_POETRY_VERSION="2.2.1"

RUN PYENV_VERSION="v2.8.7" \
    && mkdir -p "$PYENV_ROOT" \
    && git clone https://github.com/pyenv/pyenv.git "$PYENV_ROOT" \
    && cd "$PYENV_ROOT" \
    && git checkout -q "$PYENV_VERSION" \
    && PYTHON_BUILD_VERSION="42d61c48a897c74f683f5b341fb3aeac63edac87" \
    && cd "$PYENV_ROOT/plugins" \
    && git checkout -q "$PYTHON_BUILD_VERSION" ./python-build \
    && PYENV_PIP_MIGRATE_VERSION="1ddc347b5db9895927ea09bbe9d0e2de8ebf902b" \
    && PYENV_PIP_MIGRATE_DIR="$PYENV_ROOT/plugins/pyenv-pip-migrate" \
    && git clone https://github.com/pyenv/pyenv-pip-migrate.git "$PYENV_PIP_MIGRATE_DIR" \
    && cd "$PYENV_PIP_MIGRATE_DIR" \
    && git checkout -q "$PYENV_PIP_MIGRATE_VERSION"

# NOTE: pyenv install does not include the system version 3.13.16.
# System version 3.13.16 uses a symbolic link in /usr/local/.
RUN for VER in "3.10.22" "3.11.17" "3.12.15" "3.13.16" "3.14.8" "3.15.0"; \
    do \
      if [ "$VER" = "3.13.16" ]  ; then \
        ln -sf "/usr/local/" "${PYENV_ROOT}/versions/${VER}" \
        && apt-get update && apt-get install -y libssl-dev \
        && PYENV_VERSION="$VER" pip install --upgrade pip=="$ROCRO_PYTHON_PIP_VERSION" six poetry=="$ROCRO_POETRY_VERSION"; \
      elif [ "$VER" = "3.10.22" ] || [ "$VER" = "3.11.17" ] || [ "$VER" = "3.12.15" ] || [ "$VER" = "3.14.8" ] || [ "$VER" = "3.15.0" ]; then \
        apt-get update && apt-get install -y libssl-dev \
        && pyenv install $VER \
        && PYENV_VERSION="$VER" pip install --upgrade pip=="$ROCRO_PYTHON_PIP_VERSION" six poetry=="$ROCRO_POETRY_VERSION"; \
      else \
        pyenv install $VER \
        && PYENV_VERSION="$VER" pip install --upgrade pip=="$ROCRO_PYTHON_PIP_VERSION" six poetry=="$ROCRO_POETRY_VERSION"; \
      fi \
      && pyenv rehash ; \
    done \
    && pyenv global system $(pyenv versions --bare | sort -rV | xargs)

