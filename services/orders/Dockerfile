# Build context: services/orders
FROM eclipse-temurin:25.0.5.1_2-jdk@sha256:eb239215d8ac266fa3bee3a79b24274dcfb53ce7e762d24d2147685435b1aaec AS build
WORKDIR /src

# Restore dependencies (including the OpenTelemetry Java agent) in their own layer.
COPY mvnw pom.xml ./
COPY .mvn .mvn
RUN chmod +x mvnw && ./mvnw -B -q dependency:go-offline

COPY src src
RUN ./mvnw -B -DskipTests package

FROM eclipse-temurin:25.0.5.1_2-jre@sha256:9d77fb5aea608a432ba5d27f56955e785b8f7f2f646672f702d1c662d4de556c
WORKDIR /app

# curl is used by the container health check
RUN apt-get update \
    && apt-get install -y --no-install-recommends curl \
    && rm -rf /var/lib/apt/lists/* \
    && useradd --system --uid 10001 --no-create-home grot

COPY --from=build /src/target/app.jar app.jar
COPY --from=build /src/target/otel/opentelemetry-javaagent.jar opentelemetry-javaagent.jar
COPY --from=build /src/target/app-health-check-sampler.jar health-check-sampler.jar
USER 10001

ENV PORT=8082 \
    OTEL_SERVICE_NAME=grots-orders \
    OTEL_JAVAAGENT_EXTENSIONS=/app/health-check-sampler.jar \
    OTEL_TRACES_SAMPLER=grots_parentbased_always_on \
    OTEL_JAVA_EXPERIMENTAL_SPAN_ATTRIBUTES_COPY_FROM_BAGGAGE_INCLUDE=grot.ui.action
EXPOSE 8082

ENTRYPOINT ["java", "-javaagent:/app/opentelemetry-javaagent.jar", "-jar", "/app/app.jar"]
