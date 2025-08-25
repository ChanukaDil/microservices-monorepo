# Use official OpenJDK runtime as base image
FROM openjdk:21-jdk-slim

# Set working directory inside container
WORKDIR /app

# Copy the jar into the container
COPY target/product-service-1.0-SNAPSHOT.jar app.jar

# Expose the port your Spring Boot app uses (default 8080)
EXPOSE 8082

# Run the jar
ENTRYPOINT ["java", "-jar", "app.jar"]
