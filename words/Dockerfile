#serveur API REST en Java. se compile avec maven et s'exécute sur le port 8080
FROM maven:alpine AS builder
COPY pom.xml .
RUN mvn verify

COPY src src
RUN mvn verify


FROM amazoncorretto:8-alpine-jdk

COPY --from=builder /target/ /target/
CMD exec java -Xmx8m -Xms8m -jar target/words.jar