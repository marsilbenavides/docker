# Base image: Debian Trixie (testing)
FROM debian:trixie

# Build-time argument for the HandBrake source repository
ARG HANDBRAKE_GIT_URL

# Optimization flags for the compiler
ENV CFLAGS="-O3 -march=native"
ENV CXXFLAGS="-O3 -march=native"

# Install build dependencies and clone the source repository
RUN apt-get update && \
  apt-get install -y \
    git \
    build-essential \
    make \
    cmake \
    yasm \
    meson \
    nasm \
    cargo \
    cargo-c \
    pkg-config \
    libtool \
    libtool-bin \
    libglib2.0-dev \
    libgtk-3-dev \
    libavcodec-dev \
    libavformat-dev \
    libswscale-dev \
    libavutil-dev \
    libvpx-dev \
    libx264-dev \
    libx265-dev \
    libnuma-dev \
    autoconf \
    automake \
    build-essential \
    libass-dev \
    libbz2-dev \
    libfontconfig-dev \
    libfreetype6-dev \
    libfribidi-dev \
    libharfbuzz-dev \
    libjansson-dev \
    liblzma-dev \
    libmp3lame-dev \
    libnuma-dev \
    libogg-dev \
    libopus-dev \
    libsamplerate0-dev \
    libspeex-dev \
    libtheora-dev \
    libturbojpeg0-dev \
    libvorbis-dev \
    libx264-dev \
    libxml2-dev \
    libvpx-dev \
    zlib1g-dev \
    m4 \
    nasm \
    ninja-build \
    patch \
    python3 \
    pkg-config \
    tar \
    zlib1g-dev \
    appstream \
    desktop-file-utils \
    gettext \
    gstreamer1.0-libav \
    gstreamer1.0-plugins-good \
    libgstreamer-plugins-base1.0-dev \
    libgtk-4-dev \
    libva-dev \
    libva-glx2 \
    libva-x11-2 && \
  git clone ${HANDBRAKE_GIT_URL} /tmp/handbrake

# Set the working directory to the cloned repository
WORKDIR /tmp/handbrake

# Configure the build with specific options:
# --force: Overwrite existing configuration
# --launch-jobs: Use all available CPU cores for parallel compilation
# --enable-gtk: Enable GTK interface
# --enable-x265: Enable x265 encoder support
# --disable-nvenc/nvdec/qsv/amfdec: Disable hardware acceleration encoders/decoders
# --disable-libdovi: Disable DVORC support
# --launch: Start the build process
RUN ./configure \
  --force \
  --launch-jobs=$(nproc) \
  --enable-gtk \
  --enable-x265 \
  --disable-nvenc \
  --disable-nvdec \
  --disable-qsv \
  --disable-amfdec \
  --disable-libdovi && \
  echo "--- Configuration Summary ---" && \
  ./configure \
  --force \
  --launch-jobs=$(nproc) \
  --enable-gtk \
  --enable-x265 \
  --disable-nvenc \
  --disable-nvdec \
  --disable-qsv \
  --disable-amfdec \
  --disable-libdovi && \
  echo "--- Starting Build ---" && \
  ./configure --launch

# Default command to keep the container running for interactive use
CMD ["/bin/bash"]
