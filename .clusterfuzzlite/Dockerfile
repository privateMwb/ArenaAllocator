# ============================================================
# .clusterfuzzlite/Dockerfile
# Base image for building the fuzz harnesses under ClusterFuzzLite.
# ============================================================

FROM gcr.io/oss-fuzz-base/base-builder@sha256:59e7b4ef11c42c72fb639f2c7f91dde034a3e9a36e6881084fff3ab2076e2288

COPY . $SRC/ArenaAllocator
COPY .clusterfuzzlite/build.sh $SRC/

WORKDIR $SRC/ArenaAllocator
