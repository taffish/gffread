FROM debian:12-slim AS builder

ARG GFFREAD_VERSION=0.12.9
ARG GFFREAD_SHA256=3ee1a3a2db938569bcccb1e8d908503392ebf0a3f203ddaff1b967b8ade614d1
ARG DEBIAN_MIRROR=http://deb.debian.org/debian
ARG DEBIAN_SECURITY_MIRROR=http://deb.debian.org/debian-security

ENV DEBIAN_FRONTEND=noninteractive

RUN set -eux; \
    sed -i \
      -e "s|http://deb.debian.org/debian-security|${DEBIAN_SECURITY_MIRROR}|g" \
      -e "s|http://deb.debian.org/debian|${DEBIAN_MIRROR}|g" \
      /etc/apt/sources.list.d/debian.sources; \
    for attempt in 1 2 3 4 5 6; do \
      if apt-get -o Acquire::Retries=3 update \
       && apt-get -o Acquire::Retries=3 install -y --no-install-recommends \
            bash \
            build-essential \
            ca-certificates \
            curl \
            gzip \
            tar; then \
        break; \
      fi; \
      if [ "$attempt" = "6" ]; then exit 1; fi; \
      apt-get clean; \
      rm -rf /var/lib/apt/lists/*; \
      sleep 5; \
    done; \
    rm -rf /var/lib/apt/lists/*

WORKDIR /tmp/build

RUN set -eux; \
    curl \
      --fail \
      --location \
      --show-error \
      --connect-timeout 30 \
      --retry 5 \
      --retry-delay 5 \
      --retry-all-errors \
      -o gffread.tar.gz \
      "https://github.com/gpertea/gffread/releases/download/v${GFFREAD_VERSION}/gffread-${GFFREAD_VERSION}.tar.gz"; \
    echo "${GFFREAD_SHA256}  gffread.tar.gz" | sha256sum -c -; \
    mkdir -p /tmp/build/gffread; \
    tar -xzf gffread.tar.gz -C /tmp/build/gffread --strip-components=1

WORKDIR /tmp/build/gffread

RUN set -eux; \
    test -d gclib; \
    make -j"$(nproc)" release; \
    ./gffread --version | grep -Fx "${GFFREAD_VERSION}" >/dev/null; \
    ./gffread -h 2>&1 | grep -F "gffread v${GFFREAD_VERSION}. Usage:" >/dev/null; \
    mkdir -p /tmp/gffread-check; \
    cd /tmp/gffread-check; \
    printf '%b\n' \
      '##gff-version 3' \
      'chr1\tsmoke\tgene\t1\t39\t.\t+\t.\tID=gene1;Name=gene1' \
      'chr1\tsmoke\tmRNA\t1\t39\t.\t+\t.\tID=tx1;Parent=gene1' \
      'chr1\tsmoke\texon\t1\t39\t.\t+\t.\tParent=tx1' \
      'chr1\tsmoke\tCDS\t1\t39\t.\t+\t0\tParent=tx1' > ann.gff3; \
    printf '%s\n' \
      '>chr1' \
      'ATGGCCATTGTAATGGGCCGCTGAAAGGGTGCCCGATAG' > genome.fa; \
    /tmp/build/gffread/gffread ann.gff3 -T -o ann.gtf; \
    /tmp/build/gffread/gffread ann.gff3 --bed -o ann.bed; \
    /tmp/build/gffread/gffread ann.gff3 -g genome.fa -w transcripts.fa -x cds.fa -y protein.fa; \
    /tmp/build/gffread/gffread --merge ann.gff3 -o merged.gff3; \
    test -s ann.gtf; \
    test -s ann.bed; \
    test -s transcripts.fa; \
    test -s cds.fa; \
    test -s protein.fa; \
    test -s merged.gff3; \
    grep -F "transcript_id \"tx1\"" ann.gtf >/dev/null; \
    grep -F "tx1" ann.bed >/dev/null; \
    grep -F ">tx1" transcripts.fa >/dev/null; \
    grep -F ">tx1" cds.fa >/dev/null; \
    grep -F ">tx1" protein.fa >/dev/null; \
    grep -F "##gff-version 3" merged.gff3 >/dev/null; \
    install -d /opt/gffread/bin /opt/gffread/share/doc/gffread /opt/gffread/share/licenses/gffread; \
    install -m 0755 /tmp/build/gffread/gffread /opt/gffread/bin/gffread; \
    install -m 0644 /tmp/build/gffread/README.md /opt/gffread/share/doc/gffread/README.md; \
    install -m 0644 /tmp/build/gffread/LICENSE /opt/gffread/share/licenses/gffread/LICENSE; \
    printf '%s\n' "${GFFREAD_VERSION}" > /opt/gffread/VERSION

FROM debian:12-slim

ARG GFFREAD_VERSION=0.12.9
ARG DEBIAN_MIRROR=http://deb.debian.org/debian
ARG DEBIAN_SECURITY_MIRROR=http://deb.debian.org/debian-security

LABEL maintainer="taffish@163.com"

ENV DEBIAN_FRONTEND=noninteractive

RUN set -eux; \
    sed -i \
      -e "s|http://deb.debian.org/debian-security|${DEBIAN_SECURITY_MIRROR}|g" \
      -e "s|http://deb.debian.org/debian|${DEBIAN_MIRROR}|g" \
      /etc/apt/sources.list.d/debian.sources; \
    for attempt in 1 2 3 4 5 6; do \
      if apt-get -o Acquire::Retries=3 update \
       && apt-get -o Acquire::Retries=3 install -y --no-install-recommends \
            bash \
            ca-certificates \
            libgcc-s1 \
            libstdc++6; then \
        break; \
      fi; \
      if [ "$attempt" = "6" ]; then exit 1; fi; \
      apt-get clean; \
      rm -rf /var/lib/apt/lists/*; \
      sleep 5; \
    done; \
    rm -rf /var/lib/apt/lists/*

COPY --from=builder /opt/gffread /opt/gffread

ENV PATH=/opt/gffread/bin:${PATH}

RUN set -eux; \
    test "$(cat /opt/gffread/VERSION)" = "${GFFREAD_VERSION}"; \
    gffread --version | grep -Fx "${GFFREAD_VERSION}" >/dev/null; \
    gffread -h 2>&1 | grep -F "gffread v${GFFREAD_VERSION}. Usage:" >/dev/null; \
    ldd "$(command -v gffread)" | grep -F "libstdc++" >/dev/null; \
    mkdir -p /tmp/gffread-check; \
    cd /tmp/gffread-check; \
    printf '%b\n' \
      '##gff-version 3' \
      'chr1\tsmoke\tgene\t1\t39\t.\t+\t.\tID=gene1;Name=gene1' \
      'chr1\tsmoke\tmRNA\t1\t39\t.\t+\t.\tID=tx1;Parent=gene1' \
      'chr1\tsmoke\texon\t1\t39\t.\t+\t.\tParent=tx1' \
      'chr1\tsmoke\tCDS\t1\t39\t.\t+\t0\tParent=tx1' > ann.gff3; \
    printf '%s\n' \
      '>chr1' \
      'ATGGCCATTGTAATGGGCCGCTGAAAGGGTGCCCGATAG' > genome.fa; \
    gffread ann.gff3 -T -o ann.gtf; \
    gffread ann.gff3 --bed -o ann.bed; \
    gffread ann.gff3 -g genome.fa -w transcripts.fa -x cds.fa -y protein.fa; \
    gffread --merge ann.gff3 -o merged.gff3; \
    test -s ann.gtf; \
    test -s ann.bed; \
    test -s transcripts.fa; \
    test -s cds.fa; \
    test -s protein.fa; \
    test -s merged.gff3; \
    grep -F "transcript_id \"tx1\"" ann.gtf >/dev/null; \
    grep -F "tx1" ann.bed >/dev/null; \
    grep -F ">tx1" transcripts.fa >/dev/null; \
    grep -F ">tx1" cds.fa >/dev/null; \
    grep -F ">tx1" protein.fa >/dev/null; \
    grep -F "##gff-version 3" merged.gff3 >/dev/null; \
    rm -rf /tmp/gffread-check

WORKDIR /root

ENV TAFFISH_ENV=TAFFISH
ENV TAFFISH_NAME=gffread
