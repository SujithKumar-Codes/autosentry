# AutoSentry – Vehicle Compliance Monitoring Platform

AutoSentry is a vehicle compliance monitoring platform designed to help vehicle owners stay ahead of critical document expiration deadlines. The system tracks compliance-related vehicle documents, continuously monitors upcoming expirations, and proactively notifies users before deadlines are reached.

Built using a microservices architecture, AutoSentry combines Spring Boot, Apache Kafka, PostgreSQL, Angular, Docker, Prometheus, and Grafana to provide a scalable, observable, and event-driven compliance tracking solution.

---

## Problem Statement

Vehicle owners are often required to keep multiple compliance-related documents valid throughout a vehicle's lifecycle. Missing an expiry date can lead to penalties, operational disruptions, and legal issues.

Managing these deadlines manually becomes increasingly difficult as the number of vehicles grows.

AutoSentry addresses this challenge by:

* Tracking vehicle compliance information
* Monitoring approaching expiry dates
* Automatically generating reminder events
* Delivering proactive notifications before deadlines are reached

---

## Key Features

### Authentication & User Management
* User Registration
* User Login
* JWT-based Authentication
* Secure Password Hashing
* User Profile Management
* Notification Preference Management

### Vehicle Management
* Vehicle Registration
* Vehicle Ownership Tracking
* Vehicle Lookup and Retrieval
* Compliance Metadata Storage

### Compliance Monitoring
* Insurance Expiry Tracking
* Pollution Certificate Expiry Tracking
* Automated Expiry Detection
* **Distributed Scheduled Monitoring (ShedLock)**
* **Catch-up Logic (0-7 day window)**

### Notification System
* Event-Driven Notification Pipeline
* **Transactional Outbox Pattern for Guaranteed Delivery**
* Kafka-Based Messaging
* **Idempotent Consumers to Prevent Duplicate Emails**
* **Dead Letter Queue (DLQ) for Poison Pill Handling**
* Automated Email Notifications

### Infrastructure & Operations
* API Gateway Routing
* Service Discovery with Eureka
* Containerized Deployment
* Docker Compose Orchestration

### Observability
* Spring Boot Actuator
* Prometheus Metrics Collection
* Grafana Dashboards
* Loki Centralized Log Aggregation
* Health Monitoring

---

## System Architecture

The platform follows a distributed microservices architecture.

```text
                        +--------------------+
                        |  Angular Frontend  |
                        +---------+----------+
                                  |
                                  v
                        +--------------------+
                        |    API Gateway     |
                        +---------+----------+
                                  |
           +----------------------+----------------------+
           |                                             |
           v                                             v
+--------------------+                         +--------------------+
|    User Service    |                         |  Vehicle Service   |
+---------+----------+                         +---------+----------+
          |                                              |
          |                                              | Transactional Outbox
          v                                              v
   +--------------+                          +------------------------+
   |  PostgreSQL  |                          |  vehicle-expiry-topic  |
   +--------------+                          +-----------+------------+
                                                         |
                                                         | Kafka Consumer (Idempotent)
                                                         v
                                             +------------------------+
                                             |  Notification Service  |
                                             +-----------+------------+
                                                         |
                                                         v
                                                  [Email Alerts]

=============================================================================
                          INFRASTRUCTURE SERVICES
=============================================================================
+---------------+    +--------------+    +--------------+    +--------------+
| Eureka Server |    | Apache Kafka |    |  Prometheus  |    |   Grafana    |
+---------------+    +--------------+    +--------------+    +--------------+

```

### Deep-Dive: Vehicle & Notification Service Flow
Because reliable event delivery is the heart of this platform, the Producer/Consumer flow uses enterprise integration patterns to prevent data loss and duplicate alerts.

```text
================================ VEHICLE SERVICE (PRODUCER) ================================

[ API Gateway ] --(POST/PUT)--> [ VehicleController ] --> [ VehicleService ]
                                                                |
                                                     (Saves to DB Transaction)
                                                                v
                                                   +--------------------------+
                                                   |       vehicle_db         |
                                                   |  ----------------------  |
                                                   |  - vehicles              |
                                                   |  - vehicle_notifications | (Dedup Gate)
                                                   |  - outbox_events         | (Transactional Outbox)
                                                   |  - shedlock              | (Distributed Lock)
                                                   +--------------------------+

[ Scheduler Engine ]
      +---> 1. @Scheduled triggers [ VehicleExpiryScheduler ]
      +---> 2. ShedLock ensures ONLY 1 pod runs across the cluster.
      +---> 3. Queries `vehicles` (indexed on expiry dates).
      +---> 4. Checks `vehicle_notifications` (Unique constraint prevents spam).
      +---> 5. If NEW: Inserts into `vehicle_notifications` AND `outbox_events` atomically.

[ Outbox Relay ]
      +---> 1. @Scheduled polls `outbox_events` WHERE published_at IS NULL.
      +---> 2. Publishes payload to Kafka (Key = vehicleId for ordering).
      +---> 3. Updates `outbox_events` SET published_at = NOW().

                                                |
                                                v
================================ KAFKA (MESSAGE BROKER) ==================================
                                    +-----------------------+
                                    |  vehicle-expiry-topic |
                                    +-----------------------+
                                                | (On failure after retries)
                                                v
                                    +-----------------------+
                                    | vehicle-expiry-topic. |
                                    |         DLT           |
                                    +-----------------------+

                                                |
                                                v
=============================== NOTIFICATION SERVICE (CONSUMER) ============================
                                           [ VehicleExpiryConsumer ]
                                           (@KafkaListener, Manual Ack)
                                                |
                                                v
                                        [ IdempotencyService ]
                                     (INSERT INTO processed_events)
                                                |
                                        +--------------------------+
                                        |      notification_db     |
                                        |  ----------------------  |
                                        |  - processed_events      |
                                        +--------------------------+
                                                |
                                      (If insert succeeds: first time)
                                                v
                                         [ EmailService ] --> [ MAILHOG ]
```

## Event-Driven Workflow

The notification pipeline is built using Apache Kafka to decouple business logic from notification delivery, utilizing the **Transactional Outbox** pattern for zero data loss.

1. **Vehicle Registration:** A user registers or updates a vehicle. The record is saved to the database.
2. **Compliance Monitoring:** A Spring `@Scheduled` cron job (protected by **ShedLock** to prevent multi-pod race conditions) scans for vehicles expiring within 7 days.
3. **Event Generation:** When an expiry threshold is met, the service writes to a deduplication table and an `outbox_events` table in a single transaction.
4. **Outbox Relay:** A background relay polls the database and publishes the event to the `vehicle-expiry-topic` in Kafka, guaranteeing at-least-once delivery.
5. **Idempotent Consumption:** The Notification Service consumes the event and checks its `processed_events` table using a UUID `eventId`. If the event is a duplicate, it is discarded.
6. **Notification Delivery:** An email notification is generated and delivered via SMTP.
7. **Dead Letter Queue:** If email delivery repeatedly fails, the event is routed to `vehicle-expiry-topic.DLT` to prevent consumer blocking.

---

## Technology Stack

### Frontend
* Angular
* Angular Signals
* RxJS
* Tailwind CSS
* Angular HttpClient
* Route Guards
* HTTP Interceptors

### Backend
* Java 21
* Spring Boot
* Spring MVC
* Spring Security
* Spring Data JPA
* Spring Cloud
* ShedLock (Distributed Locking)

### Authentication
* JWT Authentication
* Password Encryption

### Database
* PostgreSQL

### Messaging
* Apache Kafka
* Spring Kafka (Transactional Outbox & DLQ)

### Service Discovery
* Netflix Eureka

### Infrastructure
* Docker
* Docker Compose

### Monitoring
* Prometheus
* Grafana
* Loki (Log Aggregation)
* Spring Boot Actuator

### Email
* Spring Mail
* MailHog (Development Environment)

---

## Repository Structure

AutoSentry is organized as a collection of focused repositories.

| Component | Repository | Description |
|------------|------------|------------|
| Frontend | [autosentry-client](https://github.com/SujithKumar-Codes/autosentry-client) | Angular Frontend |
| API Gateway | [autosentry-api-gateway](https://github.com/SujithKumar-Codes/autosentry-api-gateway) | Gateway Layer |
| Eureka Server | [autosentry-eureka-server](https://github.com/SujithKumar-Codes/autosentry-eureka-server) | Service Discovery |
| User Service | [autosentry-user-service](https://github.com/SujithKumar-Codes/autosentry-user-service) | Authentication & User Management |
| Vehicle Service | [autosentry-vehicle](https://github.com/ShawnSaldanha/autosentry-vehicle) | Compliance Monitoring & Kafka Producer |
| Notification Service | [autosentry-notification-service](https://github.com/SujithKumar-Codes/autosentry-notification-service) | Notification Processing & Kafka Consumer |
| Infrastructure | [autosentry-infrastructure](https://github.com/ShawnSaldanha/autosentry-infrastructure) | Docker, Kafka, Monitoring & Infrastructure |

---

## Service Responsibilities

### User Service
Responsible for:
* Registration
* Authentication
* JWT Generation
* User Profile Management
* Notification Preferences

### Vehicle Service
Responsible for:
* Vehicle Registration
* Compliance Tracking
* Expiry Monitoring via ShedLock-protected Cron Jobs
* Transactional Outbox Event Publishing

### Notification Service
Responsible for:
* Kafka Event Consumption
* Consumer-Side Idempotency (Deduplication)
* Dead Letter Queue (DLQ) Handling
* Email Delivery

### API Gateway
Responsible for:
* Centralized Request Routing
* Service Access Abstraction

### Eureka Server
Responsible for:
* Service Registration
* Service Discovery

---

## Monitoring & Observability

Every core service exposes operational metrics using Spring Boot Actuator.
Prometheus continuously collects metrics from:
* API Gateway
* User Service
* Vehicle Service
* Notification Service
* Eureka Server

Grafana provides centralized dashboards for:
* Application Health
* JVM Metrics
* Request Monitoring
* Resource Utilization
* Service Availability

Loki is integrated via Logback to aggregate and centralize logs from all microservices.

---

## Development Infrastructure

The platform can be executed locally using Docker Compose.
Infrastructure components include:
* PostgreSQL
* Apache Kafka (KRaft mode)
* Kafka UI
* MailHog
* Prometheus
* Grafana
* Loki
* Eureka Server
* API Gateway
* User Service
* Vehicle Service
* Notification Service

---

## Current Compliance Modules

Currently supported:
* Insurance Expiry Monitoring
* Pollution Certificate Expiry Monitoring

---

## Product Roadmap

Planned future enhancements include:
* Fitness Certificate Monitoring
* Road Tax Expiry Monitoring
* SMS Notifications
* WhatsApp Notifications
* Mobile Application
* Fleet Management Support
* Role-Based Access Control
* CI/CD Pipelines
* Kubernetes Deployment
* Distributed Tracing (Micrometer/Zipkin)
* Production Email Providers (SendGrid/AWS SES)

---

## Team

AutoSentry was developed collaboratively using a Git-based branching workflow.
Contributors participated in the design, implementation, integration, testing, and debugging of the microservices ecosystem, including backend services, frontend development, infrastructure configuration, and system integration.

---

## Project Status

**Active Development**
AutoSentry is a fully functional vehicle compliance monitoring platform with all core features implemented and tested.
The project remains under active development as additional compliance modules, notification channels, infrastructure improvements, and SaaS-oriented capabilities are introduced.

---

## License

This project is currently intended for educational, portfolio, and demonstration purposes.
