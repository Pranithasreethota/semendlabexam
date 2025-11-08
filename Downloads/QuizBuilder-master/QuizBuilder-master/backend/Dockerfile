# Use OpenJDK 11 as the base image
FROM openjdk:11-jdk-slim

# Set the working directory
WORKDIR /app

# Copy the Maven wrapper and pom.xml
COPY mvnw .
COPY mvnw.cmd .
COPY .mvn .mvn
COPY pom.xml .

# Copy the source code
COPY src ./src

# Build the application
RUN ./mvnw clean package -DskipTests

# Expose the port the app runs on
EXPOSE 9096

# Run the application
CMD ["java", "-jar", "target/quiz-builder-backend-0.0.1-SNAPSHOT.jar"]