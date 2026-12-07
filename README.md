<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset=".github/assets/banner-dark.svg">
    <source media="(prefers-color-scheme: light)" srcset=".github/assets/banner-light.svg">
    <img src=".github/assets/banner-dark.svg" width="100%" alt="QuickBite: an order moves through created, paid, preparing and delivered.">
  </picture>
</p>

The start of a food-delivery backend built as microservices. So far there is one service, the order service, with an `Order` entity, a status lifecycle, a repository and a service layer on PostgreSQL. It has no REST controller yet.

![Java](https://img.shields.io/badge/Java-21-2F2A1A?logo=openjdk&logoColor=FF6F59)
![Spring Boot](https://img.shields.io/badge/Spring_Boot-3.5-2F2A1A?logo=springboot&logoColor=FF6F59)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-17-2F2A1A?logo=postgresql&logoColor=FFD166)
![Status](https://img.shields.io/badge/status-early-FFD166?labelColor=2F2A1A)

## The order

An `Order` is stored in the `orders` table with a customer id, a restaurant id, a total (`BigDecimal`), a status (stored as text) and a creation time. `OrderServiceImpl` sets the status to `CREATED` and the time when an order is created, and can fetch one order or all orders.

```mermaid
stateDiagram-v2
    [*] --> CREATED
    CREATED --> PAYMENT_PENDING
    PAYMENT_PENDING --> PAID
    PAID --> PREPARING
    PREPARING --> READY_FOR_PICKUP
    READY_FOR_PICKUP --> OUT_FOR_DELIVERY
    OUT_FOR_DELIVERY --> DELIVERED
    DELIVERED --> [*]
    CREATED --> CANCELLED
    PAYMENT_PENDING --> CANCELLED
```

The enum `OrderStatus` defines these eight values. Only `CREATED` is set by the code today. The arrows show the intended flow.

## Architecture

```mermaid
flowchart LR
    S["OrderService<br/>createOrder, getOrder, getAllOrders"] --> R["OrderRepository<br/>Spring Data JPA"]
    R --- DB[("PostgreSQL 17<br/>database quickbite")]
```

## Run it

You need JDK 21 and Docker.

```bash
docker compose up -d                       # PostgreSQL 17 on port 5432
cd order-service
./mvnw spring-boot:run                     # port 8081
```

Because there is no controller, the service starts and creates the `orders` table but exposes no endpoints.

## Next steps

- REST controller and DTOs for orders.
- Restaurant, payment and delivery services.

## Things to know

- The PostgreSQL password is a literal value in `docker-compose.yml` and in `order-service/src/main/resources/application.properties`. Use an environment variable or a `.env` file, and change the password if it is in use anywhere.

## Project structure

```
docker-compose.yml        PostgreSQL 17
order-service/src/main/java/com/quickbite/order_service/
├── entity/       Order, OrderStatus
├── repository/   OrderRepository
└── service/      OrderService, OrderServiceImpl
```

## Author

**Shaik Nayeem Basha**, Associate Software Engineer.
[GitHub](https://github.com/Nayeemshaik29) · [LinkedIn](https://www.linkedin.com/in/nayeem-shaik29/)
