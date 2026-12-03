FROM debian:bookworm-slim

RUN apt-get update                                \
    && apt-get install -y --no-install-recommends \
        bash ca-certificates curl tar gzip        \
        lib32gcc-s1 lib32stdc++6 libstdc++6       \
        python3 python3-venv                      \
    && rm -rf /var/lib/apt/lists/*

ARG SERVER_UID=10001
ARG SERVER_GID=10001

RUN groupadd -g "$SERVER_GID" server                             \
    && useradd -m -u "$SERVER_UID" -g server -s /bin/bash server \
    && mkdir -p /data                                            \
    && chown server:server /data                                 \
    && chmod 0755 /data

USER server
ENV HOME=/home/server
WORKDIR /home/server

RUN mkdir steam                                                               \
    && curl -fsSL                                                             \
        https://client-update.steamstatic.com/installer/steamcmd_linux.tar.gz \
        -o /tmp/steamcmd.tar.gz                                               \
    && tar -xzf /tmp/steamcmd.tar.gz -C steam                                 \
    && rm /tmp/steamcmd.tar.gz

COPY --chown=server:server scripts /home/server

RUN python3 -m venv .venv \
    && .venv/bin/pip install --no-cache-dir pyyaml

VOLUME /data
EXPOSE 2302/udp 2303/udp 2304/udp 2305/udp 2306/udp

ENTRYPOINT ["bash", "app.bash"]
