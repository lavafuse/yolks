# ----------------------------------
# Environment: ClickHouse
# ----------------------------------
FROM --platform=$TARGETOS/$TARGETARCH clickhouse/clickhouse-server:26.8

LABEL author="Lavafuse" maintainer="contact@lavafuse.net"

## 公式イメージの docker_related_config.xml を置き換え、Calagopus 向けの設定を追加する
## (ENTRYPOINT / CMD は公式イメージのまま。Calagopus のテンプレートから calagopus-relay 経由で /entrypoint.sh が呼ばれる)
COPY --chown=root:root --chmod=644 config.d/docker_related_config.xml config.d/calagopus.xml /etc/clickhouse-server/config.d/
