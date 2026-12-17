# Lab 11: Spring Boot Actuators and Spring Boot Admin Server

This branch contains the implementation and monitoring setup for **OrderService** and **Spring Boot Admin Server** (`admin-server`).

## Project Structure

- **OrderService** (runs on port `8081`): REST API for managing customer orders backed by MongoDB (`mongodb://localhost:27017/orderdb`, collection `orders`), with Spring Boot Actuator enabled and registered as a client with the Admin Server.
- **admin-server** (runs on port `8888`): Spring Boot Admin Server dashboard (`@EnableAdminServer`) that monitors registered services via their Actuator endpoints.

## Prerequisites

- Java 17+
- Maven (`./mvnw` / `./mvnw.cmd` or `mvn`)
- MongoDB running locally on `localhost:27017`
- Postman (or `curl` / browser) for testing endpoints and viewing the dashboard

## How to Run

1. **Start MongoDB** locally on `mongodb://localhost:27017`.
2. **Start Spring Boot Admin Server** first (port `8888`):
   - Run the `admin-server` application (`AdminServerApplication`).
3. **Start OrderService** (port `8081`):
   - Run the `OrderService` application so it connects to MongoDB and registers with `http://localhost:8888`.

## Key Endpoints & Dashboard

### Order API (`http://localhost:8081`)
- `POST /api/orders` — Create a new order (e.g., `customerId`, `product`, `amount`)
- `GET /api/orders/allorders` — Retrieve all orders
- `GET /api/orders/customer/{customerId}` — Retrieve orders for a specific customer
- `PUT /api/orders/{id}` — Update an order by ID
- `DELETE /api/orders/{id}` — Delete an order by ID

### Spring Boot Actuator (`http://localhost:8081/actuator`)
- `GET /actuator` — Discovery endpoint listing exposed Actuator endpoints
- `GET /actuator/info` — Application metadata and custom `info.*` properties
- `GET /actuator/health` — Application and component health status (including disk space and MongoDB)
- `GET /actuator/beans` — Spring beans in the application context
- `GET /actuator/metrics` (and `/actuator/metrics/jvm.memory.used`) — Runtime and JVM metrics

### Spring Boot Admin Dashboard (`http://localhost:8888`)
- Open `http://localhost:8888` in a browser to inspect **Wallboard**, **Applications**, **Journal** (registration, status changes, and endpoint detection), and instance details (Health, Metrics, Beans, Environment, and Loggers).
