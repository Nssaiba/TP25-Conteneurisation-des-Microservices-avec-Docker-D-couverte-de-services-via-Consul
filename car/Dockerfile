# Étape 1 : Build Maven
FROM maven:3.8.4-eclipse-temurin-17 AS builder
WORKDIR /app

COPY pom.xml .
COPY src ./src

RUN mvn clean package -DskipTests

# Étape 2 : Runtime
FROM eclipse-temurin:17-jdk-alpine
VOLUME /tmp

WORKDIR /app
COPY --from=builder /app/target/*.jar voiture-service.jar

ENTRYPOINT ["java","-jar","voiture-service.jar"]
