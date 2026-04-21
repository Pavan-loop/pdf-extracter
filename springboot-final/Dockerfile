FROM maven:3.9-eclipse-temurin-17 AS builder
WORKDIR /app
RUN apt-get update && apt-get install -y wget && rm -rf /var/lib/apt/lists/*
COPY pom.xml .
RUN mvn dependency:go-offline -B
COPY src ./src
RUN mvn package -DskipTests

FROM eclipse-temurin:17-jre
WORKDIR /app

# Correct Debian syntax
RUN groupadd --system --gid 1001 spring && \
  useradd --system --uid 1001 --gid spring --no-create-home springuser

RUN mkdir -p /app/uploads && chown springuser:spring /app/uploads

COPY --from=builder /app/target/*.jar app.jar
RUN chown springuser:spring app.jar

USER springuser

EXPOSE 8080

HEALTHCHECK --interval=30s --timeout=10s --start-period=90s --retries=5 \
  CMD wget -qO- http://localhost:8080/hello || exit 1

ENTRYPOINT ["java", \
  "-XX:+UseContainerSupport", \
  "-XX:MaxRAMPercentage=75", \
  "-jar", "app.jar"]