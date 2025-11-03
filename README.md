# 🏥 Patient Management System – Cloud-Native Microservices on AWS

A **microservices system** built with **Spring Boot**, **AWS CDK**, and **Docker**, showcasing modern **cloud-native architecture** and **Infrastructure as Code (IaC)** best practices.

This project simulates a **Patient Management Platform** with services for authentication, patient records, billing, and analytics.
---

## 🚀 Tech Stack Overview

| Layer | Technology |
|-------|-------------|
| **Language** | Java 21 |
| **Frameworks** | Spring Boot, Spring Cloud Gateway |
| **Infrastructure as Code (IaC)** | AWS CDK (Java SDK) |
| **Containerization** | Docker |
| **Database** | Amazon RDS (PostgreSQL) |
| **Messaging** | Amazon MSK (Kafka) |
| **Load Balancing** | AWS Application Load Balancer (ALB) |
| **Networking** | Amazon VPC with private subnets, NAT |
| **Health Checks** | Route 53 TCP health checks |
| **CI/CD Ready** | GitHub + AWS Deploy hooks |
| **Testing** | JUnit + RestAssured for integration tests |

---

## 🧩 Microservices Architecture

Each service is containerized and deployed as an **ECS Fargate Task** within a single **ECS Cluster**, connected through **VPC** networking.

### 🧠 Services

| Service | Port | Description |
|----------|------|-------------|
| **Auth Service** | 4005 | Handles user registration and login, issues JWT tokens. |
| **Patient Service** | 4000 | Manages patient records and interacts with Billing + Kafka. |
| **Billing Service** | 4001 / 9001 | Manages billing operations and exposes gRPC endpoint. |
| **Analytics Service** | 4002 | Processes data from Kafka for analytics. |
| **API Gateway** | 4004 | Routes and validates requests using Spring Cloud Gateway and JWT. |

---

## ☁️ AWS Infrastructure

All AWS resources are created and configured programmatically using **AWS CDK (Java)**.  
The `LocalStack.java` class defines the entire infrastructure stack.

### 🏗 Key Resources

#### 🧱 VPC
- Custom VPC (`PatientManagementVPC`) with **private subnets**
- Provides isolated networking for ECS, RDS, and Kafka brokers

#### 🗄 Amazon RDS
- Two PostgreSQL instances:
  - `AuthServiceDB`
  - `PatientServiceDB`
- Auto-generated credentials stored securely in AWS Secrets Manager
- Configured with **automatic cleanup (RemovalPolicy.DESTROY)** for testing environments

#### 🩺 Route 53 Health Checks
- TCP-based checks for each RDS instance
- Runs every 30 seconds to ensure DBs are reachable

#### 📊 Amazon MSK (Managed Kafka)
- Kafka cluster for asynchronous communication between services
- Used primarily by Analytics and Patient microservices

#### 🧰 ECS (Elastic Container Service)
- Cluster: `PatientManagementCluster`
- Services deployed using **Fargate** (serverless containers)
- Each microservice runs in its own container with custom environment variables

#### ⚖️ ALB (Application Load Balancer)
- Automatically created for API Gateway
- Handles HTTP routing and health checking of the gateway service

---

## 🧠 Infrastructure Code Example

Below is a snippet from the CDK stack showing ECS service creation:

```java
FargateService authService =
    createFargateService("AuthService",
        "auth-service",
        List.of(4005),
        authServiceDb,
        Map.of("JWT_SECRET", "Y2hhVEc3aHJnb0hYTzMyZ2ZqVkpiZ1RkZG93YWxrUkM="));
