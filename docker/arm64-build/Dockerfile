# aspia ARM64 编译镜像：Ubuntu 20.04 (glibc 2.31) + 全套工具链
# 目的：把"每次 workflow run 都重新 apt/编译工具链"变成"拉一次镜像"。
# glibc 2.31 与银河麒麟 V10 SP1 一致，产物可直接在麒麟上运行。
FROM ubuntu:20.04

ENV DEBIAN_FRONTEND=noninteractive
SHELL ["/bin/bash", "-c"]

# ---------------------------------------------------------------- 1) 编译依赖
RUN apt-get update -o Acquire::Retries=5 \
 && apt-get install -y --no-install-recommends -o Acquire::Retries=5 \
      ca-certificates curl wget git unzip zip tar file bzip2 xz-utils \
      python3 python3-pip python3-setuptools make ninja-build linux-libc-dev \
      software-properties-common gnupg \
      pkg-config autoconf autoconf-archive automake libtool libtool-bin m4 gettext \
      bison flex gperf perl \
      libx11-dev libx11-xcb-dev libxext-dev libxfixes-dev libxi-dev libxtst-dev \
      libxdamage-dev libxrender-dev libxrandr-dev \
      libxcb1-dev libxcb-icccm4-dev libxcb-image0-dev libxcb-keysyms1-dev \
      libxcb-randr0-dev libxcb-render-util0-dev libxcb-shape0-dev libxcb-sync-dev \
      libxcb-xfixes0-dev libxcb-xinerama0-dev libxcb-xkb-dev \
      libxcb-util0-dev libxcb-cursor-dev libxcb-xinput-dev libxcb-composite0-dev \
      libdrm-dev libxkbcommon-dev libsystemd-dev libxkbcommon-x11-dev libfontconfig1-dev \
      libdbus-1-dev libgl1-mesa-dev libglu1-mesa-dev \
      libgbm-dev libegl1-mesa-dev \
      libpam0g-dev libpolkit-gobject-1-dev libcap-dev \
      libpulse-dev libasound2-dev libssl-dev zlib1g-dev libxkbfile-dev \
      libwayland-dev libffi-dev \
 && rm -rf /var/lib/apt/lists/*

# ------------------------------------------------------------------- 2) gcc-11
# focal 默认 gcc 9.4，Qt6 6.11 需要更新的编译器；PPA 的 gpg key 偶发超时，失败就手动加 key
RUN (add-apt-repository -y ppa:ubuntu-toolchain-r/test \
      || (apt-key adv --keyserver keyserver.ubuntu.com --recv-keys 1E9377A2BA9EF27F \
          && echo "deb http://ppa.launchpad.net/ubuntu-toolchain-r/test/ubuntu focal main" \
                 > /etc/apt/sources.list.d/toolchain.list)) \
 && apt-get update -o Acquire::Retries=5 \
 && apt-get install -y --no-install-recommends gcc-11 g++-11 \
 && update-alternatives --install /usr/bin/gcc gcc /usr/bin/gcc-11 100 \
 && update-alternatives --install /usr/bin/g++ g++ /usr/bin/g++-11 100 \
 && update-alternatives --install /usr/bin/cc cc /usr/bin/gcc-11 100 \
 && update-alternatives --install /usr/bin/c++ c++ /usr/bin/g++-11 100 \
 && rm -rf /var/lib/apt/lists/*

# ------------------------------------------------------- 3) python 3.10 (conda-forge)
# focal 的 python3 是 3.8，vcpkg 的 meson 要求 >=3.10；deadsnakes 在 focal 无 arm64 包。
# 只把 /usr/local/bin/python3 换掉，/usr/bin/python3 保持系统版本不动。
RUN mkdir -p /opt/bin \
 && curl -sSL --retry 5 --retry-delay 5 -o /opt/bin/micromamba \
      https://github.com/mamba-org/micromamba-releases/releases/latest/download/micromamba-linux-aarch64 \
 && chmod +x /opt/bin/micromamba \
 && /opt/bin/micromamba create -y -p /opt/py310 -c conda-forge python=3.10 \
 && ln -sf /opt/py310/bin/python3 /usr/local/bin/python3 \
 && ln -sf /opt/py310/bin/python3 /usr/local/bin/python3.10 \
 && rm -rf /opt/py310/pkgs /root/.cache

# ---------------------------------------------------------------- 4) autoconf 2.72
# libxext 等 vcpkg port 要求 autoconf >= 2.70，focal 自带 2.69
RUN curl -sSL --retry 5 -o /tmp/autoconf.tgz https://ftp.gnu.org/gnu/autoconf/autoconf-2.72.tar.gz \
 && tar xzf /tmp/autoconf.tgz -C /opt \
 && cd /opt/autoconf-2.72 \
 && ./configure --prefix=/opt/autoconf >/dev/null \
 && make -j4 >/dev/null && make install >/dev/null \
 && cd / && rm -rf /opt/autoconf-2.72 /tmp/autoconf.tgz \
 && for t in autoconf autoreconf autoheader autom4te ifnames autoscan; do \
      ln -sf /opt/autoconf/bin/$t /usr/local/bin/$t; done

# ------------------------------------------------------------------- 5) bison 3.8.2
# libxkbcommon 1.13 的 meson 要求 bison >= 3.6，focal 自带 3.5.1。
# 注意：vcpkg 的 port 环境里 /usr/local/bin 不生效，必须覆盖 /usr/bin/bison
RUN curl -sSL --retry 5 -o /tmp/bison.tgz https://ftp.gnu.org/gnu/bison/bison-3.8.2.tar.gz \
 && tar xzf /tmp/bison.tgz -C /opt \
 && cd /opt/bison-3.8.2 \
 && ./configure --prefix=/opt/bison >/dev/null \
 && make -j4 >/dev/null && make install >/dev/null \
 && cd / && rm -rf /opt/bison-3.8.2 /tmp/bison.tgz \
 && ln -sf /opt/bison/bin/bison /usr/bin/bison \
 && ln -sf /opt/bison/bin/yacc  /usr/bin/yacc \
 && ln -sf /opt/bison/bin/bison /usr/local/bin/bison

# --------------------------------------------------------------- 6) pipewire 头文件
# focal 只有 pipewire 0.2，aspia 的 source/host/CMakeLists.txt 要 libpipewire-0.3。
# aspia 编译期只用头文件（运行期 dlopen），所以给 0.3.65 头 + 手写 .pc 即可，
# 产物不依赖目标机上的 pipewire。
RUN curl -sSL --retry 5 -o /tmp/pw.tgz \
      https://github.com/PipeWire/pipewire/archive/refs/tags/0.3.65.tar.gz \
 && tar xzf /tmp/pw.tgz -C /opt \
 && mkdir -p /usr/include/pipewire /usr/include/spa /usr/lib/pkgconfig \
 && cp -r /opt/pipewire-0.3.65/src/pipewire/. /usr/include/pipewire/ \
 && cp -r /opt/pipewire-0.3.65/spa/include/spa/. /usr/include/spa/ \
 && sed -e 's/@PIPEWIRE_VERSION_MAJOR@/0/; s/@PIPEWIRE_VERSION_MINOR@/3/; s/@PIPEWIRE_VERSION_MICRO@/65/; s/@PIPEWIRE_API_VERSION@/0.3/' \
      /usr/include/pipewire/version.h.in > /usr/include/pipewire/version.h \
 && rm -f /usr/include/pipewire/version.h.in \
 && printf '%s\n' 'prefix=/usr' 'includedir=${prefix}/include' '' \
      'Name: libpipewire-0.3' 'Description: PipeWire headers (dynamic loading only)' \
      'Version: 0.3.65' 'Cflags: -I${includedir}' 'Libs:' \
      > /usr/lib/pkgconfig/libpipewire-0.3.pc \
 && rm -rf /opt/pipewire-0.3.65 /tmp/pw.tgz

# ------------------------------------------- 6b) libdrm 2.4.121 (focal 的 2.4.100 太老)
# source/host/screen_capturer_kms.cc 用到 DRM_MODE_CONNECTOR_USB，focal 的 libdrm 2.4.100
# 头文件里没有这个枚举 → 编译报 'DRM_MODE_CONNECTOR_USB was not declared'。装新版到 /usr/local。
RUN set -e; \
    /opt/py310/bin/python3 -m pip install --no-cache-dir --upgrade meson ninja; \
    cd /tmp; \
    (curl -fsSL --retry 5 -o libdrm.tar.xz https://dri.freedesktop.org/libdrm/libdrm-2.4.121.tar.xz \
      || curl -fsSL --retry 5 -L -o libdrm.tar.xz https://gitlab.freedesktop.org/mesa/drm/-/archive/libdrm-2.4.121/drm-libdrm-2.4.121.tar.gz); \
    mkdir -p src; \
    case "$(file -b libdrm.tar.xz)" in \
      *XZ*) tar -xJf libdrm.tar.xz -C src --strip-components=1 ;; \
      *)    tar -xzf libdrm.tar.xz -C src --strip-components=1 ;; \
    esac; \
    cd src; \
    /opt/py310/bin/meson setup build --prefix=/usr/local -Dtests=false -Dman-pages=disabled -Dvalgrind=disabled -Dintel=disabled -Dradeon=disabled -Damdgpu=disabled -Dnouveau=disabled -Dvmwgfx=disabled; \
    ninja -C build; \
    ninja -C build install; \
    cp -f /usr/local/include/libdrm/*.h /usr/include/libdrm/; \
    cp -f /usr/local/include/xf86drm.h /usr/local/include/xf86drmMode.h /usr/local/include/libsync.h /usr/include/; \
    cp -f /usr/local/lib/pkgconfig/libdrm.pc /usr/lib/aarch64-linux-gnu/pkgconfig/libdrm.pc; \
    cd /; rm -rf /tmp/src /tmp/libdrm.tar.xz; \
    pkg-config --modversion libdrm

# -------------------------------------------------------------------- 7) cmake 3.31.6
# aspia 的 CMakePresets 要求 cmake >= 3.30，focal 自带 3.16
RUN curl -sSL --retry 5 -o /tmp/cmake.tgz \
      https://github.com/Kitware/CMake/releases/download/v3.31.6/cmake-3.31.6-linux-aarch64.tar.gz \
 && tar xzf /tmp/cmake.tgz -C /opt \
 && ln -sf /opt/cmake-3.31.6-linux-aarch64/bin/cmake /usr/local/bin/cmake \
 && ln -sf /opt/cmake-3.31.6-linux-aarch64/bin/ctest /usr/local/bin/ctest \
 && ln -sf /opt/cmake-3.31.6-linux-aarch64/bin/cpack /usr/local/bin/cpack \
 && rm -f /tmp/cmake.tgz

ENV PATH="/opt/py310/bin:/opt/autoconf/bin:/usr/local/bin:$PATH"
ENV PKG_CONFIG_PATH="/usr/local/lib/pkgconfig:/usr/local/lib/aarch64-linux-gnu/pkgconfig"

# ------------------------------------------------------------------- 8) 自检
RUN set -e; \
    gcc --version | head -1; \
    cmake --version | head -1; \
    ninja --version; \
    autoconf --version | head -1; \
    bison --version | head -1; \
    python3 --version; \
    pkg-config --modversion libpipewire-0.3; \
    echo "OK"

# ---- gh CLI (for release step inside container) ----
RUN set -eux; \
    mkdir -p -m 755 /etc/apt/keyrings; \
    curl -fsSL https://cli.github.com/packages/githubcli-archive-keyring.gpg -o /etc/apt/keyrings/githubcli-archive-keyring.gpg; \
    chmod go+r /etc/apt/keyrings/githubcli-archive-keyring.gpg; \
    echo "deb [arch=arm64 signed-by=/etc/apt/keyrings/githubcli-archive-keyring.gpg] https://cli.github.com/packages stable main" > /etc/apt/sources.list.d/github-cli.list; \
    apt-get update; \
    apt-get install -y --no-install-recommends gh; \
    rm -rf /var/lib/apt/lists/*; \
    gh --version

