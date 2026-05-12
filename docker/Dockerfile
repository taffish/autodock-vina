FROM python:3.10-slim-bookworm

ARG VINA_VERSION=1.2.7
ARG TARGETARCH

ENV DEBIAN_FRONTEND=noninteractive

RUN apt-get update \
 && apt-get install -y --no-install-recommends \
      ca-certificates \
      curl \
      build-essential \
      swig \
      libboost-all-dev \
      libgomp1 \
      libstdc++6 \
 && rm -rf /var/lib/apt/lists/*

RUN set -eux; \
    case "${TARGETARCH:-$(dpkg --print-architecture)}" in \
      amd64) VINA_ARCH="x86_64" ;; \
      arm64) VINA_ARCH="aarch64" ;; \
      *) echo "unsupported architecture: ${TARGETARCH:-$(dpkg --print-architecture)}" >&2; exit 1 ;; \
    esac; \
    base_url="https://github.com/ccsb-scripps/AutoDock-Vina/releases/download/v${VINA_VERSION}"; \
    for tool in vina vina_split; do \
      curl -fsSL --retry 3 \
        -o "/usr/local/bin/${tool}" \
        "${base_url}/${tool}_${VINA_VERSION}_linux_${VINA_ARCH}"; \
      chmod 0755 "/usr/local/bin/${tool}"; \
    done

RUN python -m pip install --no-cache-dir --upgrade pip setuptools wheel \
 && python -m pip install --no-cache-dir \
      "vina==${VINA_VERSION}" \
      numpy \
      scipy \
      rdkit \
      meeko \
      gemmi \
      prody

ENV PATH=/usr/local/bin:${PATH}

RUN vina --help >/dev/null \
 && vina_split --help >/dev/null \
 && mk_prepare_ligand.py -h >/dev/null \
 && mk_prepare_receptor.py -h >/dev/null \
 && mk_export.py -h >/dev/null \
 && python -c "import vina, rdkit, meeko, gemmi, prody"

WORKDIR /root

ENV TAFFISH_ENV=TAFFISH
ENV TAFFISH_NAME=autodock-vina

