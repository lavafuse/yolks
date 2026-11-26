FROM debian:trixie-slim

ENV DEBIAN_FRONTEND=noninteractive

RUN apt-get update \
	&& apt-get upgrade -y \
	&& apt-get install -y --no-install-recommends \
		ca-certificates \
		curl \
		iproute2 \
		procps \
		tini \
		tzdata \
	&& rm -rf /var/lib/apt/lists/*

ENV         USER=container
ENV         HOME=/home/container
ENV         LANG=C.UTF-8
WORKDIR     /home/container

STOPSIGNAL  SIGINT

COPY        --chown=root:root --chmod=755 ./entrypoint.sh /entrypoint.sh
ENTRYPOINT  ["/usr/bin/tini", "-g", "--"]
CMD         ["/entrypoint.sh"]