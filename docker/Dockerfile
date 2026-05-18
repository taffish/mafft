ARG MAFFT_VERSION=7.525
ARG MAFFT_SOURCE_SHA256=2876f4adc1a2de4ed206bc40896763bf208bf1a02bda52f8bfdd91cf52d73e4a
ARG DEBIAN_MIRROR=http://deb.debian.org/debian
ARG DEBIAN_SECURITY_MIRROR=http://deb.debian.org/debian-security

FROM debian:12-slim AS builder

ARG MAFFT_VERSION
ARG MAFFT_SOURCE_SHA256
ARG DEBIAN_MIRROR
ARG DEBIAN_SECURITY_MIRROR

ENV DEBIAN_FRONTEND=noninteractive

RUN set -eux; \
    sed -i "s|http://deb.debian.org/debian|${DEBIAN_MIRROR}|g; s|http://deb.debian.org/debian-security|${DEBIAN_SECURITY_MIRROR}|g" /etc/apt/sources.list.d/debian.sources; \
    apt-get update; \
    apt-get install -y --no-install-recommends \
        build-essential \
        ca-certificates \
        curl \
        gawk \
        golang-go \
    ; \
    rm -rf /var/lib/apt/lists/*

WORKDIR /tmp/build/mafft

RUN set -eux; \
    curl --retry 5 --retry-delay 2 --retry-all-errors -fsSL \
        "https://mafft.cbrc.jp/alignment/software/mafft-${MAFFT_VERSION}-with-extensions-src.tgz" \
        -o mafft-src.tgz; \
    echo "${MAFFT_SOURCE_SHA256}  mafft-src.tgz" | sha256sum -c -; \
    tar -xzf mafft-src.tgz --strip-components=1; \
    make -C core clean; \
    make -C core PREFIX=/opt/mafft DASH_CLIENT=dash_client -j"$(nproc)"; \
    make -C core PREFIX=/opt/mafft DASH_CLIENT=dash_client install; \
    make -C extensions clean; \
    make -C extensions PREFIX=/opt/mafft -j1; \
    make -C extensions PREFIX=/opt/mafft install; \
    cp -a /opt/mafft/share/man/man1/mafft.1 /opt/mafft/share/man/man1/mafft-homologs.1 /opt/mafft/libexec/mafft/; \
    mkdir -p /opt/mafft/share/doc/mafft; \
    cp -a README.md license license.extensions readme.bk test /opt/mafft/share/doc/mafft/; \
    /opt/mafft/bin/mafft --version 2>&1 | grep -F "v${MAFFT_VERSION}" >/dev/null; \
    test -x /opt/mafft/libexec/mafft/mxscarnamod; \
    test -x /opt/mafft/libexec/mafft/dash_client

FROM debian:12-slim

ARG MAFFT_VERSION
ARG DEBIAN_MIRROR
ARG DEBIAN_SECURITY_MIRROR

ENV DEBIAN_FRONTEND=noninteractive

RUN set -eux; \
    sed -i "s|http://deb.debian.org/debian|${DEBIAN_MIRROR}|g; s|http://deb.debian.org/debian-security|${DEBIAN_SECURITY_MIRROR}|g" /etc/apt/sources.list.d/debian.sources; \
    apt-get update; \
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
    mafft --version 2>&1 | grep -F "v${MAFFT_VERSION}" >/dev/null; \
    mafft --help 2>&1 | grep -F "MAFFT v${MAFFT_VERSION}" >/dev/null; \
    mafft --man 2>&1 | grep -F "MAFFT" >/dev/null; \
    test -x /opt/mafft/libexec/mafft/mxscarnamod; \
    test -x /opt/mafft/libexec/mafft/dash_client; \
    ruby -c /opt/mafft/bin/mafft-homologs.rb >/dev/null; \
    ruby -c /opt/mafft/bin/mafft-sparsecore.rb >/dev/null; \
    perl -c /opt/mafft/libexec/mafft/mafftash_premafft.pl >/dev/null; \
    perl -c /opt/mafft/libexec/mafft/seekquencer_premafft.pl >/dev/null; \
    ldd /opt/mafft/libexec/mafft/tbfast | grep -F libc >/dev/null

RUN set -eux; \
    mkdir -p /tmp/mafft-check; \
    cd /tmp/mafft-check; \
    printf '%s\n' \
        '>seq1' 'ACGTACGTACGT' \
        '>seq2' 'ACGTCGTTACGT' \
        '>seq3' 'ACGTTGCAACGT' > dna.fa; \
    for cmd in mafft linsi ginsi einsi fftns fftnsi nwns nwnsi; do \
        "$cmd" --thread 1 --quiet dna.fa > "${cmd}.fa"; \
        test "$(grep -c '^>' "${cmd}.fa")" = 3; \
    done; \
    printf '%s\n' \
        '>p1' 'ACGTACGT' \
        '>p2' 'ACGTTCGT' > profile1.fa; \
    printf '%s\n' \
        '>p3' 'ACGTACGA' \
        '>p4' 'ACGTTTGA' > profile2.fa; \
    mafft-profile profile1.fa profile2.fa > profile.fa; \
    test "$(grep -c '^>' profile.fa)" = 4; \
    mafft-distance dna.fa > distance.tsv; \
    test -s distance.tsv; \
    cp /opt/mafft/share/doc/mafft/test/samplerna rna.fa; \
    mafft-qinsi --thread 1 --quiet rna.fa > qinsi.fa; \
    mafft-xinsi --thread 1 --quiet rna.fa > xinsi.fa; \
    grep -q '^>' qinsi.fa; \
    grep -q '^>' xinsi.fa; \
    rm -rf /tmp/mafft-check

WORKDIR /root

ENV TAFFISH_ENV=TAFFISH
ENV TAFFISH_NAME=mafft
