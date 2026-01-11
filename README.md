# Kafka Spring Cloud Docker Stream

This project demonstrates a Kafka Streaming application using Spring Cloud Stream and Docker.

## Prerequisites
- Java 21
- Docker & Docker Compose
- Maven

## Running the Project
1. Start Kafka and Zookeeper:
   ```bash
   docker-compose up -d
   ```
2. Build and run the application:
   ```bash
   ./mvnw spring-boot:run
   ```
