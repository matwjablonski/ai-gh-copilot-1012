# syntax=docker/dockerfile:1
FROM maven:3.9-eclipse-temurin-21 AS build
WORKDIR /build
COPY pom.xml .
COPY src ./src
RUN --mount=type=cache,target=/root/.m2 mvn -B package

FROM eclipse-temurin:21-jre
WORKDIR /app
RUN mkdir -p /app/data && chown -R 10001:0 /app
COPY --from=build /build/target/taskflow-0.1.0-SNAPSHOT.jar /app/taskflow.jar
USER 10001
EXPOSE 8080
ENTRYPOINT ["java", "-jar", "/app/taskflow.jar"]
