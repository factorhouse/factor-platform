FROM amazoncorretto:25.0.4

ARG VERSION
ARG RELEASE

LABEL name="Factor Platform for Distributed Systems" \
      maintainer="support@factorhouse.io" \
      vendor="Factor House" \
      version=$VERSION \
      release=$RELEASE \
      summary="Empower engineers, analysts and business leaders with a platform that unifies management of your entire data ecosystem, starting with Apache Kafka® and Apache Flink®." \
      description="A unified control plane for real-time data streaming that brings together Apache Kafka®, Apache Flink®, and beyond. Built for scale, engineered for speed. Factor Platform delivers full visibility and control across technologies, regions, and teams."

COPY resources/eula.txt /licenses/eula.txt
COPY target/platform-java25-standalone.jar /opt/factorhouse/lib/factor-platform.jar
COPY resources/entrypoint.sh /usr/local/bin/factor-platform.sh

EXPOSE 3000

RUN yum install shadow-utils -y

RUN groupadd -g 1001 factorhouse && \
    useradd -r -u 1001 -g factorhouse factorhouse

RUN mkdir -p /opt/factorhouse/tmp
RUN chown -R factorhouse:factorhouse /opt/factorhouse

RUN yum remove shadow-utils -y

USER factorhouse

# sun-misc-unsafe: https://github.com/protocolbuffers/protobuf/issues/20760#issuecomment-3546144385
ENV JVM_OPTS="-server -Djdk.trackAllThreads=false --sun-misc-unsafe-memory-access=allow --enable-native-access=ALL-UNNAMED -Dorg.xerial.snappy.tempdir=/opt/factorhouse/tmp-XX:MaxInlineLevel=15 -Djava.awt.headless=true -XX:InitialRAMPercentage=70 -XX:MaxRAMPercentage=70 -XX:+UseCompactObjectHeaders -XX:+UseStringDeduplication"
CMD ["/usr/local/bin/factor-platform.sh"]
