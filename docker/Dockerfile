# Refresh the Debian 12 index only after checking both native manifests.
ARG BASE=debian:12-slim@sha256:8fc23199a66929a35c183c2592c022cd5a99f07fd512fc0e1b9cee4b7329fe2c
ARG MAFFT_VERSION=7.526
ARG MAFFT_COMMIT=ee9799916df6a5d5103d46d54933f8eb6d28e244
ARG MAFFT_SOURCE_SHA256=7897aec89f651458a05f8ee3cbafe526fbb309e86025eb329059ecdf9a72886a
# Debian package versions follow signed Bookworm updates. Use both mirror
# arguments to restore a matched archive and security mirror if needed.
ARG DEBIAN_MIRROR=http://deb.debian.org/debian
ARG DEBIAN_SECURITY_MIRROR=http://deb.debian.org/debian-security

FROM ${BASE} AS builder

ARG MAFFT_VERSION
ARG MAFFT_COMMIT
ARG MAFFT_SOURCE_SHA256
ARG DEBIAN_MIRROR
ARG DEBIAN_SECURITY_MIRROR

ENV DEBIAN_FRONTEND=noninteractive

RUN set -eux; \
    sed -i "s|^URIs: http://deb.debian.org/debian$|URIs: ${DEBIAN_MIRROR}|; s|^URIs: http://deb.debian.org/debian-security$|URIs: ${DEBIAN_SECURITY_MIRROR}|" /etc/apt/sources.list.d/debian.sources; \
    apt-get -o Acquire::Retries=3 update; \
    apt-get install -y --no-install-recommends \
        build-essential \
        ca-certificates \
        curl \
        gawk \
        golang-go \
    ; \
    rm -rf /var/lib/apt/lists/*

WORKDIR /tmp/build/mafft

# The source page still lists 7.525 tarballs. GitLab v7.526 includes the
# extensions. If the archive changes, verify the peeled commit and its tree
# before refreshing the checksum.
RUN set -eux; \
    curl --proto '=https' --retry 5 --retry-delay 2 --retry-all-errors -fsSL \
        "https://gitlab.com/sysimm/mafft/-/archive/${MAFFT_COMMIT}/mafft-${MAFFT_COMMIT}.tar.gz" \
        -o mafft-src.tgz; \
    echo "${MAFFT_SOURCE_SHA256}  mafft-src.tgz" | sha256sum -c -; \
    tar -xzf mafft-src.tgz --strip-components=1; \
    make -C core clean; \
    make -C core PREFIX=/opt/mafft DASH_CLIENT=dash_client -j2; \
    make -C core PREFIX=/opt/mafft DASH_CLIENT=dash_client install; \
    make -C extensions clean; \
    make -C extensions PREFIX=/opt/mafft -j1; \
    make -C extensions PREFIX=/opt/mafft install; \
    cp -a /opt/mafft/share/man/man1/mafft.1 /opt/mafft/share/man/man1/mafft-homologs.1 /opt/mafft/libexec/mafft/; \
    doc=/opt/mafft/share/doc/mafft; \
    mkdir -p "$doc"; \
    cp -a README.md license license.extensions test "$doc/"; \
    cp extensions/mxscarna_src/README "$doc/MXSCARNA.README"; \
    cp extensions/mxscarna_src/vienna/COPYING "$doc/Vienna.COPYING"; \
    cp extensions/mxscarna_src/probconsRNA/README "$doc/ProbConsRNA.README"; \
    cp -L /usr/share/doc/golang-1.19-go/copyright "$doc/Go.copyright"; \
    /opt/mafft/bin/mafft --version 2>&1 | grep -F "v${MAFFT_VERSION}" >/dev/null; \
    test -x /opt/mafft/libexec/mafft/mxscarnamod; \
    test -x /opt/mafft/libexec/mafft/dash_client

FROM ${BASE}

ARG MAFFT_VERSION
ARG DEBIAN_MIRROR
ARG DEBIAN_SECURITY_MIRROR

ENV DEBIAN_FRONTEND=noninteractive

RUN set -eux; \
    sed -i "s|^URIs: http://deb.debian.org/debian$|URIs: ${DEBIAN_MIRROR}|; s|^URIs: http://deb.debian.org/debian-security$|URIs: ${DEBIAN_SECURITY_MIRROR}|" /etc/apt/sources.list.d/debian.sources; \
    apt-get -o Acquire::Retries=3 update; \
    apt-get install -y --no-install-recommends \
        bash \
        ca-certificates \
        file \
        gawk \
        gzip \
        libgcc-s1 \
        libstdc++6 \
        libwww-perl \
        lynx \
        man-db \
        perl \
        ruby \
    ; \
    rm -rf /var/lib/apt/lists/*

COPY --from=builder /opt/mafft /opt/mafft

ENV PATH=/opt/mafft/bin:${PATH}
ENV MAFFT_HOME=/opt/mafft

RUN set -eux; \
    command -v mafft; \
    command -v linsi; \
    command -v ginsi; \
    command -v einsi; \
    command -v fftns; \
    command -v fftnsi; \
    command -v nwns; \
    command -v nwnsi; \
    command -v mafft-qinsi; \
    command -v mafft-xinsi; \
    command -v mafft-profile; \
    command -v mafft-distance; \
    command -v bash; \
    command -v ruby; \
    command -v perl; \
    command -v file; \
    command -v lynx; \
    command -v gawk; \
    command -v gzip; \
    test -r /opt/mafft/share/man/man1/mafft.1; \
    test -r /opt/mafft/share/man/man1/mafft-homologs.1; \
    test -r /opt/mafft/share/doc/mafft/README.md; \
    test -r /opt/mafft/share/doc/mafft/license; \
    test -r /opt/mafft/share/doc/mafft/license.extensions; \
    test -r /opt/mafft/share/doc/mafft/test/samplerna; \
    test -x /opt/mafft/libexec/mafft/mxscarnamod; \
    test -x /opt/mafft/libexec/mafft/dash_client; \
    test -x /opt/mafft/libexec/mafft/tbfast; \
    test -x /opt/mafft/libexec/mafft/mafft-profile; \
    test -x /opt/mafft/libexec/mafft/mafft-distance; \
    test -x /opt/mafft/libexec/mafft/mafftash_premafft.pl; \
    test -x /opt/mafft/libexec/mafft/seekquencer_premafft.pl; \
    test "$(mafft --version 2>&1)" = "v${MAFFT_VERSION} (2024/Apr/26)"; \
    printf '>one\nAAAAAAAA\n>two\nAAAAAAAT\n' | mafft --quiet --thread 1 - > /tmp/check.fa; \
    test "$(grep -c '^>' /tmp/check.fa)" = 2; \
    rm /tmp/check.fa

WORKDIR /root

ENV TAFFISH_ENV=TAFFISH
ENV TAFFISH_NAME=mafft
