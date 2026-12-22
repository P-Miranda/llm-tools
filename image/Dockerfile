FROM debian:trixie

# libexpat1, libncursesw6, libmpc3, libmpfr6: RISC-V toolchains. perl, zlib1g-dev: verilator.
RUN apt-get update && apt-get install -y --no-install-recommends \
      bc bison build-essential ca-certificates clang-format curl file flex gawk git jq kitty-terminfo \
      less libreoffice-calc libreoffice-draw libexpat1 libmpc3 libmpfr6 libncursesw6 \
      librsvg2-bin libxml2-utils perl poppler-utils procps python3 python3-pip \
      python3-venv ripgrep tmux unzip xz-utils zlib1g-dev \
    && rm -rf /var/lib/apt/lists/*

# Vivado xsim: libtinfo.so.5 (dropped after bookworm) and the locale its scripts set in LC_ALL.
RUN curl -fsSLo /tmp/libtinfo5.deb \
      https://deb.debian.org/debian/pool/main/n/ncurses/libtinfo5_6.4-4_amd64.deb \
    && echo 'dd347f794e651039e7b4c391f86c674fed7f415b3dca6b0937beb0d470f09c1a  /tmp/libtinfo5.deb' \
      | sha256sum -c - \
    && dpkg -i /tmp/libtinfo5.deb && rm /tmp/libtinfo5.deb
RUN apt-get update && apt-get install -y --no-install-recommends locales \
    && rm -rf /var/lib/apt/lists/* \
    && echo 'en_US.UTF-8 UTF-8' > /etc/locale.gen && locale-gen

# From iob-soc-int install_core.sh, except verible (mounted).
RUN python3 -m venv /opt/venv \
    && /opt/venv/bin/pip install --no-cache-dir \
      matplotlib mypy==1.19.1 black==26.3.1 numpy scipy parse pyserial wavedrom

# Prefer IPv4: msb accepts IPv6 connections that never get an answer when the host has no IPv6 route.
RUN echo 'precedence ::ffff:0:0/96 100' > /etc/gai.conf

# Neovim binary, config and plugins are copied from the host by vmwork build.
COPY --from=nvim-bin . /opt/nvim
RUN ln -s /opt/nvim/bin/nvim /usr/local/bin/nvim

# pi needs Node >=22.19 (trixie ships 20). Latest version when first built; docker caches it afterwards.
RUN arch=$(dpkg --print-architecture | sed 's/amd64/x64/') \
    && base=https://nodejs.org/dist/latest-v22.x \
    && file=$(curl -fsSL $base/SHASUMS256.txt | grep -o "node-v[0-9.]*-linux-$arch.tar.xz" | head -1) \
    && curl -fsSL $base/$file | tar -xJ -C /usr/local --strip-components=1 \
    && npm install -g @earendil-works/pi-coding-agent@latest && npm cache clean --force \
    && chown -R 1000:1000 /usr/local/lib/node_modules /usr/local/bin

# Login shells reset PATH, and tmux starts login shells by default.
RUN echo 'set -g default-command bash' > /etc/tmux.conf

RUN useradd -m -u 1000 -s /bin/bash agent
USER agent
WORKDIR /home/agent
RUN curl -fsSL https://claude.ai/install.sh | bash
COPY --chown=agent:agent home/ /home/agent/
COPY --chown=agent:agent --from=nvim-config . /home/agent/.config/nvim
COPY --chown=agent:agent --from=nvim-data . /home/agent/.local/share/nvim
# home/.claude and home/.pi/agent reach the state mount through vmwork sync.
RUN ln -s .gitconfig.work .gitconfig && rm -rf .claude .pi/agent \
    && ln -s .vmstate/claude .claude && mkdir -p .pi && ln -s ../.vmstate/pi .pi/agent
ENV HOME=/home/agent \
    PATH=/home/agent/.local/bin:/opt/venv/bin:/usr/local/bin:/usr/bin:/bin \
    LANG=C.UTF-8
CMD ["bash"]
