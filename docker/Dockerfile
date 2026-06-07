ARG CHECKM2_BASE_PLATFORM=linux/amd64
FROM --platform=${CHECKM2_BASE_PLATFORM} mambaorg/micromamba:1.5.1

ARG CHECKM2_VERSION=1.1.0
ARG CHECKM2_SOURCE_SHA256=7978e4ca08ae8ea3285931b955d1a4818684f9f955995837e98e6ab7ff90674f

LABEL maintainer="taffish@163.com"

USER root

ENV DEBIAN_FRONTEND=noninteractive

RUN set -eux; \
    for attempt in 1 2 3 4 5; do \
      if apt-get -o Acquire::Retries=3 update \
       && apt-get -o Acquire::Retries=3 install -y --no-install-recommends \
            bash \
            bzip2 \
            ca-certificates \
            curl \
            gzip \
            tar; then \
        break; \
      fi; \
      if [ "$attempt" = "5" ]; then exit 1; fi; \
      apt-get clean; \
      rm -rf /var/lib/apt/lists/*; \
      sleep 5; \
    done; \
    rm -rf /var/lib/apt/lists/*

RUN set -eux; \
    micromamba create -y -n checkm2 -c conda-forge -c bioconda \
      python=3.12 \
      scikit-learn=1.6.1 \
      numpy \
      diamond=2.1.11 \
      tensorflow=2.17 \
      lightgbm \
      pandas \
      scipy \
      prodigal=2.6.3 \
      setuptools \
      requests \
      packaging \
      tqdm \
      pip; \
    micromamba clean --all --yes

ENV PATH=/opt/conda/envs/checkm2/bin:/opt/conda/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
ENV LD_LIBRARY_PATH=/opt/conda/envs/checkm2/lib
ENV PYTHONNOUSERSITE=1

SHELL ["/bin/bash", "-o", "pipefail", "-c"]

WORKDIR /tmp/build

RUN set -eux; \
    curl --retry 5 --retry-delay 2 --retry-all-errors -fsSL \
      "https://github.com/chklovski/CheckM2/archive/refs/tags/${CHECKM2_VERSION}.tar.gz" \
      -o checkm2.tar.gz; \
    echo "${CHECKM2_SOURCE_SHA256}  checkm2.tar.gz" | sha256sum -c -; \
    tar -xzf checkm2.tar.gz; \
    python -m pip install --no-cache-dir --no-deps "./CheckM2-${CHECKM2_VERSION}"; \
    mkdir -p /opt/checkm2/share/doc/checkm2 /opt/checkm2/share/licenses/checkm2; \
    cp "CheckM2-${CHECKM2_VERSION}/README.md" "CheckM2-${CHECKM2_VERSION}/CHANGELOG.md" /opt/checkm2/share/doc/checkm2/; \
    cp "CheckM2-${CHECKM2_VERSION}/LICENSE" /opt/checkm2/share/licenses/checkm2/LICENSE; \
    rm -rf /tmp/build

RUN set -eux; \
    checkm2 --version 2>&1 | grep -Fx "${CHECKM2_VERSION}" >/dev/null; \
    checkm2 -h 2>&1 | grep -F "CheckM2 v${CHECKM2_VERSION}" >/dev/null; \
    checkm2 predict -h 2>&1 | grep -F -- "--database_path" >/dev/null; \
    checkm2 database -h 2>&1 | grep -F -- "--no_write_json_db" >/dev/null; \
    checkm2 testrun -h 2>&1 | grep -F -- "--database_path" >/dev/null; \
    python -c 'from checkm2 import version; from checkm2.versionControl import VersionControl; import tensorflow, lightgbm, sklearn, pandas, numpy, scipy; assert version.__version__ == "1.1.0"; db = VersionControl().return_highest_compatible_DB_version(); assert db == ("3", "10.5281/zenodo.14897628"); assert VersionControl().checksum_test_genomes()'; \
    diamond version 2>&1 | grep -F "diamond version 2.1.11" >/dev/null; \
    prodigal -v 2>&1 | grep -F "Prodigal V2.6.3" >/dev/null

RUN set -eux; \
    tmp=/tmp/checkm2-db-boundary; \
    rm -rf "${tmp}"; \
    mkdir -p "${tmp}"; \
    if checkm2 database --current >"${tmp}/run.log" 2>&1; then \
      cat "${tmp}/run.log" >&2; \
      exit 1; \
    fi; \
    grep -F "DIAMOND database not found" "${tmp}/run.log" >/dev/null; \
    rm -rf "${tmp}"

RUN set -eux; \
    tmp=/tmp/checkm2-negative; \
    rm -rf "${tmp}"; \
    mkdir -p "${tmp}/input"; \
    printf '>tiny\nATGAAATAA\n' > "${tmp}/input/tiny.fna"; \
    if checkm2 testrun --threads 1 --database_path "${tmp}/missing.dmnd" >"${tmp}/run.log" 2>&1; then \
      cat "${tmp}/run.log" >&2; \
      exit 1; \
    fi; \
    grep -Ei "File does not exist|No such file|database|DIAMOND" "${tmp}/run.log" >/dev/null; \
    rm -rf "${tmp}"

WORKDIR /root

ENTRYPOINT []
CMD []

ENV TAFFISH_ENV=TAFFISH
ENV TAFFISH_NAME=checkm2
