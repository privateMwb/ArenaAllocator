# ============================================================
# .clusterfuzzlite/Dockerfile
# Base image for building the fuzz harnesses under ClusterFuzzLite.
# ============================================================

FROM gcr.io/oss-fuzz-base/base-builder@sha256:cad605b956f8d7a51ad216ff632bd8d8cd7236c8bf1e62e0161dc6c2d6b0a6db

COPY . $SRC/ArenaAllocator
COPY .clusterfuzzlite/build.sh $SRC/

WORKDIR $SRC/ArenaAllocator
