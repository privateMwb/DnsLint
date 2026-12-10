# ============================================================
# .clusterfuzzlite/Dockerfile
# Base image for building the fuzz harnesses under ClusterFuzzLite.
# Dependabot keeps the pinned digest current.
# ============================================================

FROM gcr.io/oss-fuzz-base/base-builder@sha256:2e30be41ad03cb314da9e391c1e3ffac654ea7f340835710d2fdf9cff699139a

COPY . $SRC/DnsLint
COPY .clusterfuzzlite/build.sh $SRC/

WORKDIR $SRC/DnsLint
