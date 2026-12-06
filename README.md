# QuickBite 🍔

<p align="center"><img src="docs/banner.svg" width="100%" alt="QuickBite banner"/></p>

> A food-delivery backend, started as a **microservice system**. The Order Service is built first; restaurant, payment, delivery and gateway services follow.

![Java](https://img.shields.io/badge/Java-21-orange?logo=openjdk)
![Spring Boot](https://img.shields.io/badge/Spring%20Boot-3.x-6DB33F?logo=springboot)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-17-336791?logo=postgresql&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-Compose-2496ED?logo=docker&logoColor=white)
![Status](https://img.shields.io/badge/status-in%20progress-F28C28)

## 🎯 What it does

A customer places an order at a restaurant; the order moves through a lifecycle until it is delivered or cancelled.

```mermaid
stateDiagram-v2
    [*] --> CREATED
    CREATED --> PAYMENT_PENDING
    PAYMENT_PENDING --> PAID
    PAID --> PREPARING
    PREPARING --> READY_FOR_PICKUP
    READY_FOR_PICKUP --> OUT_FOR_DELIVERY
    OUT_FOR_DELIVERY --> DELIVERED
    CREATED --> CANCELLED
    PAYMENT_PENDING --> CANCELLED
    DELIVERED --> [*]
```

## 🏗️ Architecture

```mermaid
flowchart LR
    C["📱 Client"] --> OS["Order Service<br/>Spring Boot 21"]
    OS --- DB[("PostgreSQL 17<br/>quickbite")]
    OS -.->|planned| RS["Restaurant Service"]
    OS -.->|planned| PS["Payment Service"]
    OS -.->|planned| DS["Delivery Service"]
```

Solid boxes exist today; dotted ones are the roadmap.

## 🧱 Order Service

Layered design: `entity` → `repository` (Spring Data JPA) → `service` (interface + implementation) with Bean Validation on input.

| Field | Type |
|---|---|
| `id` | Long |
| `customerId`, `restaurantId` | Long |
| `totalAmount` | BigDecimal |
| `status` | `OrderStatus` enum |
| `createdAt` | LocalDateTime |

## 🚀 Run it

```bash
docker compose up -d                # Postgres 17 on :5432
cd order-service && ./mvnw spring-boot:run
```

## 🗺️ Roadmap

- [x] Order entity, status lifecycle, repository and service layer
- [ ] REST controllers and DTOs
- [ ] Restaurant and Payment services
- [ ] Kafka events between services
- [ ] API Gateway and service discovery

---

<p align="center">Built by <a href="https://github.com/Nayeemshaik29"><b>Shaik Nayeem Basha</b></a> · <a href="https://nayeem-shaik.vercel.app">Portfolio</a></p>
