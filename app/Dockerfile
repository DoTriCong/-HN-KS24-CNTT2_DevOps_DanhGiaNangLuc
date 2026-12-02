# Build stage - uses Gradle with JDK 17
FROM gradle:8.10.2-jdk17 AS builder

WORKDIR /build

# Copy Gradle wrapper and build files
COPY gradlew gradlew.bat gradle/ ./
COPY build.gradle settings.gradle ./

COPY src ./src

RUN ./gradlew bootJar --no-daemon


FROM eclipse-temurin:17-jre-alpine

WORKDIR /app

RUN addgroup -S appuser && adduser -S appuser -G appuser

COPY --from=builder /build/build/libs/shoplite.jar ./app.jar

RUN chown -R appuser:appuser /app

USER appuser

EXPOSE 8080

HEALTHCHECK --interval=30s --timeout=10s --start-period=60s --retries=3 \
    CMD wget --no-verbose --tries=1 --spider http://localhost:8080/actuator/health || exit 1

ENTRYPOINT ["java", "-jar", "app.jar"]
