Java Spring Microservices

A complete microservices ecosystem built with Spring Boot, Spring Cloud, Kafka, gRPC, and LocalStack.
The system demonstrates a real-world healthcare workflow involving patients, authentication, billing, analytics, and centralized API routing.

🚀 Architecture Overview

This project follows a distributed microservices architecture where each service is independently deployable, owns its own data, and communicates via REST, Kafka events, or gRPC.

Core Services
1. Auth Service (auth-service/)

Handles user authentication & JWT token generation

Provides login + token validation APIs

Uses Spring Security & H2 DB (data.sql)

2. Patient Service (patient-service/)

Manages patient creation, updates, retrieval & deletion

Publishes patient events to Kafka

Communicates with Billing Service using gRPC

Handles validation & custom exceptions

3. Billing Service (billing-service/)

Exposes gRPC endpoints for billing account creation

Interacts with Patient Service through generated protobuf classes

Independent Spring Boot service

4. Analytics Service (analytics-service/)

Consumes patient events from Kafka

Processes and stores analytics-related data

Uses patient_event.proto for event schema

5. API Gateway (api-gateway/)

Central entry point for all external requests

Routes traffic to underlying services

Applies JWT validation via custom Gateway Filter

Supports multiple environment configs (application.yml, application-prod.yml)

🔧 Infrastructure
LocalStack (infrastructure/)

Provides local AWS-like environment for queues/topics if needed

Includes deployment script: localstack-deploy.sh

Integration Tests (integration-tests/)

End-to-end tests covering:

Authentication flow

Patient lifecycle

🧪 API & gRPC Requests

Handy request collections included:

api-requests/ → HTTP test files for Auth & Patient APIs

grpc-requests/ → Sample gRPC request for Billing Service

🐳 Docker Support

Each service contains a Dockerfile enabling containerized deployment and orchestration.

📦 Tech Stack Summary

**Java 17+

Spring Boot**

Spring Cloud Gateway

Kafka

gRPC + Protobuf

Spring Security + JWT

LocalStack

Docker

H2 / SQL Databases