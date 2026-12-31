# syntax=docker/dockerfile:1.4

FROM node:25.9.0 AS csv2rdf-builder
ENV BASE_URL=https://prismdb.takanakahiko.me
COPY --from=csv2rdf package.json package-lock.json* /app/csv2rdf/
WORKDIR /app/csv2rdf
RUN npm ci
COPY --from=csv2rdf . /app/csv2rdf/
COPY --from=data . /app/_data/
RUN mkdir -p /app/csv2rdf/output
RUN npm run start

# 7.2.17 以降は、匿名の SPARQL から使える組み込み関数が既定で制限されている。バージョンを下げないこと
FROM openlink/virtuoso-opensource-7:7.2.17@sha256:0dbe1ab4fa0cb7bbafc1f6c0c2b0a5d6f22d918dbd17672f2ddb24580aa6756a

ARG DBA_PASSWORD

COPY ./scripts /scripts
# ベースイメージの VOLUME (/database) に置いたデータはイメージに残らないため /data を使う
RUN install -d -o virtuoso -g virtuoso /data
COPY --from=csv2rdf-builder --chown=virtuoso:virtuoso /app/csv2rdf/output /data/toLoad

USER virtuoso
WORKDIR /data

RUN DBA_PASSWORD="${DBA_PASSWORD}" bash /scripts/setup.sh

ENV PORT 8080

ENTRYPOINT []
CMD ["bash", "/scripts/start.sh"]
