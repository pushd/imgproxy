ARG BASE_IMAGE_VERSION="v4.1.9"

FROM ghcr.io/imgproxy/imgproxy-base:${BASE_IMAGE_VERSION} AS build

COPY . .
RUN docker/build.sh

#===== proper libheif ======

# Install x265 build dependency
RUN apt-get update && apt-get install -y \
    ninja-build cmake git libx265-dev nasm pkg-config

COPY docker/libheif-x265-pools.patch /tmp/libheif-x265-pools.patch

# Rebuild libheif with x265 instead of kvazaar. RPATH points to /opt/imgproxy/lib so libheif
# loads the base image's libde265 1.0.16 instead of bullseye's 1.0.11 (which miscolors 10-bit).
# The base image's own libheif.so.1.23.x is removed so only this build is left.
RUN git clone --depth 1 --branch v1.23.7 https://github.com/strukturag/libheif.git /tmp/libheif \
    && cd /tmp/libheif \
    && git apply /tmp/libheif-x265-pools.patch \
    && mkdir _build && cd _build \
    && PKG_CONFIG_PATH=/opt/imgproxy/lib/pkgconfig CFLAGS="-O3" CXXFLAGS="-O3" cmake \
        -G"Ninja" \
        -DCMAKE_BUILD_TYPE=Release \
        -DCMAKE_INSTALL_PREFIX=/opt/imgproxy \
        -DCMAKE_PREFIX_PATH=/opt/imgproxy \
        -DCMAKE_INSTALL_RPATH=/opt/imgproxy/lib \
        -DCMAKE_BUILD_WITH_INSTALL_RPATH=ON \
        --preset=release-noplugins \
        -DBUILD_SHARED_LIBS=1 \
        -DWITH_EXAMPLES=0 \
        -DWITH_KVAZAAR=0 \
        -DWITH_X265=1 \
        -DWITH_DAV1D=1 \
        -DWITH_DAV1D_PLUGIN=0 \
        -DWITH_AOM_DECODER=0 \
        -DWITH_AOM_ENCODER=0 \
        .. \
    && ninja install/strip \
    && find /opt/imgproxy/lib -maxdepth 1 -name 'libheif.so.1.*' ! -name 'libheif.so.1.23.7' -delete \
    && rm -rf /tmp/libheif

# ==================================================================================================
# Final image

# Python 3.11 to match the compiled extension the dither plugin ships. This is no
# longer the same distro as imgproxy-base, which moved to Ubuntu; the binary built
# there runs here anyway. Bullseye is not an option: its package pool has been
# pruned, so apt can resolve versions it can no longer download.
FROM python:3.11-slim-bookworm
LABEL maintainer="Sergey Alexandrovich <darthsim@gmail.com>"

RUN apt-get update \
  && apt-get upgrade -y \
  && apt-get install -y --no-install-recommends \
    bash \
    ca-certificates \
    libsm6 \
    liblzma5 \
    libzstd1 \
    libpcre3 \
    fontconfig-config \
    media-types \
    libjemalloc2 \
    libtcmalloc-minimal4 \
    libx265-199 \
  && ln -s /usr/lib/$(uname -m)-linux-gnu/libjemalloc.so.2 /usr/local/lib/libjemalloc.so \
  && ln -s /usr/lib/$(uname -m)-linux-gnu/libtcmalloc_minimal.so.4 /usr/local/lib/libtcmalloc_minimal.so \
  && rm -rf /var/lib/apt/lists/*

# ====== PUSHD DITHER ========
# This is a temporary solution to install pushd-dither
RUN apt-get update \
    && apt-get install -y --no-install-recommends \
      python3 \
      python3-pip \
      python3-dev \
      gfortran \
      libopencv-dev \
      curl \
      zstd \
      build-essential \
      cmake \
      git

RUN CMAKE_BUILD_PARALLEL_LEVEL=1 pip3 install scikit-image==0.22.0 scipy==1.11.4 opencv-python numpy Pillow dlib==19.24.4 --break-system-packages

# https://pushd.slack.com/archives/C07A4MNKDE2/p1755641040891479?thread_ts=1755542357.600459&cid=C07A4MNKDE2
RUN pip3 install git+https://github.com/pushd/pyamg.git@v5.2.0_with_pinned_scm --break-system-packages

COPY plugins/pushd-dither /opt/pushd-dither/

# numpy.distutils needs the stdlib distutils, which setuptools otherwise shadows
# with a vendored copy that dropped msvccompiler. Only works while the plugin is on
# Python 3.11; 3.12 removed stdlib distutils, so setup.py has to move off
# numpy.distutils before then.
RUN cd /opt/pushd-dither \
    && SETUPTOOLS_USE_DISTUTILS=stdlib python3 -m pip install -e . --break-system-packages --target=/usr/local/lib/python3.11/

# decompress LUTs
RUN cd /opt/pushd-dither/lut_dither \
    && zstd -fd --rm lab_13_hack.interpol_clarabel.npy.zst \
    && zstd -fd --rm rgb_13.interpol_clarabel.npy.zst \
    && zstd -fd --rm hpminde_rgb.npy.zst

# provision vendored tools
RUN /opt/pushd-dither/vendor/provision-vendored.sh

# ====== END PUSHD DITHER ========

COPY --from=build /opt/imgproxy/ /opt/imgproxy/
COPY --from=build /usr/local/bin/imgproxy /usr/local/bin/imgproxy
COPY docker/entrypoint.sh /usr/local/bin/

COPY NOTICE /usr/local/share/doc/imgproxy/

ENV VIPS_WARNING=0
ENV MALLOC_ARENA_MAX=2
ENV FONTCONFIG_PATH=/etc/fonts
ENV IMGPROXY_MALLOC=malloc

RUN groupadd -r imgproxy \
  && useradd -r -u 999 -g imgproxy imgproxy \
  && mkdir -p /var/cache/fontconfig \
  && chmod 777 /var/cache/fontconfig

# Disable SVE on ARM64. SVE is slower than NEON on Amazon Graviton 3
ENV VIPS_VECTOR=167772160

# run as root to allow vendored tools to run
#USER 999

ENTRYPOINT [ "entrypoint.sh" ]
CMD ["imgproxy"]

EXPOSE 8080
