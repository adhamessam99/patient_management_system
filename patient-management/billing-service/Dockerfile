FROM maven:3.9.9-eclipse-temurin-21 AS builder

WORKDIR /app

# Copy pom.xml first to leverage Docker cache for dependencies
COPY pom.xml .

# Download dependencies
RUN mvn dependency:go-offline -B

# Copy the actual project files
COPY src ./src

# Build the app (skip tests to avoid DB errors)
RUN mvn clean package -DskipTests

# ------------------
FROM openjdk:21-jdk AS runner

WORKDIR /app

# Copy only the built jar from builder stage
COPY --from=builder /app/target/billing-service-0.0.1-SNAPSHOT.jar ./app.jar

EXPOSE 4001
EXPOSE 9001

ENTRYPOINT ["java", "-jar", "app.jar"]