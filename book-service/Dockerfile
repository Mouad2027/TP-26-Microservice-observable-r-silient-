# ===============================================
# Dockerfile for Book Service
# Author: Goaichi Mouad
# GitHub: https://github.com/Mouad2027
# ===============================================

# Build Stage
# Use Maven with Eclipse Temurin JDK 21 to compile the application
FROM maven:3.9.9-eclipse-temurin-21 AS build
WORKDIR /app

# Copy Maven configuration and source code
COPY pom.xml .
COPY src ./src

# Build the application (skip tests for faster builds)
RUN mvn -q -DskipTests package

# Runtime Stage
# Use lightweight JRE image for running the application
FROM eclipse-temurin:21-jre-jammy

# Install curl for health checks and clean up to reduce image size
RUN apt-get update && apt-get install -y curl && rm -rf /var/lib/apt/lists/*

WORKDIR /app

# Copy the compiled JAR from the build stage
COPY --from=build /app/target/*.jar app.jar

# Set Spring profile for Docker environment
ENV SPRING_PROFILES_ACTIVE=docker

# Expose the application port
EXPOSE 8081

# Run the Spring Boot application
ENTRYPOINT ["java","-jar","/app/app.jar"]
