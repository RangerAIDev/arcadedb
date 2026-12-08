# The stock ArcadeDB image of build 20984a3006e508d6cd3f535230525a991bc9c345 with one change: the classes of the
# full-text `where` fix (ArcadeData/arcadedb#15362), compiled from this branch, replace their originals in the engine jar.
# Every other file of the image is the stock one.
#
# Build from the repository root:
#   docker buildx build --platform linux/amd64,linux/arm64 -f docker-patched/Dockerfile -t <registry>/<name>:<tag> --push .
ARG STOCK=arcadedata/arcadedb@sha256:2b9676951edc4c132ebe706c56cf1819c76a2cdf076389abe8be767456ca0f40

FROM --platform=$BUILDPLATFORM eclipse-temurin:25-jdk AS build
WORKDIR /src
COPY . .
RUN ./mvnw -B -ntp -pl engine -am package -DskipTests -Dmaven.buildNumber.skip=true -Dmaven.buildNumber.revisionOnScmFailure=20984a30

FROM ${STOCK} AS stock

FROM build AS overlay
COPY --from=stock /home/arcadedb/lib/arcadedb-engine-26.12.1-SNAPSHOT.jar /tmp/arcadedb-engine-26.12.1-SNAPSHOT.jar
RUN cd /src/engine/target/classes \
    && jar uf /tmp/arcadedb-engine-26.12.1-SNAPSHOT.jar \
       com/arcadedb/index/fulltext/FullTextTopKSearch*.class \
       com/arcadedb/query/sql/executor/RIDFilter*.class

FROM ${STOCK}
COPY --from=overlay --chown=1000:1000 --chmod=644 /tmp/arcadedb-engine-26.12.1-SNAPSHOT.jar /home/arcadedb/lib/arcadedb-engine-26.12.1-SNAPSHOT.jar
