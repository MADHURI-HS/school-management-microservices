# School Management Microservices Platform

A distributed, multi-service backend system built with **Spring Boot** and **Spring Cloud**, demonstrating core microservices architecture patterns: centralized configuration, dynamic service discovery, API gateway routing, inter-service communication, and distributed tracing.

The system manages schools and students as two independently deployable services, communicating with each other through a gateway rather than direct coupling.

---

## What it does

- Create and manage **schools** and **students** as separate, independently running services
- Fetch a school along with all of its enrolled students — internally, this triggers a live call from the School service to the Student service via OpenFeign
- Every request is traced end-to-end across services using Zipkin, so the full request path and latency at each hop is visible

---

## Tech stack

| Layer | Technology |
|---|---|
| Language | Java 21 |
| Framework | Spring Boot 3.0.5, Spring Cloud 2022.0.2 |
| Build tool | Maven |
| Service discovery | Netflix Eureka |
| Configuration | Spring Cloud Config Server (native profile) |
| API Gateway | Spring Cloud Gateway |
| Inter-service communication | OpenFeign |
| Database | PostgreSQL (one per service) |
| Distributed tracing | Zipkin, Micrometer Tracing |
| Infrastructure | Docker Compose |

---

## Architecture

```mermaid
flowchart TB
    Client([Client]) --> GW[API Gateway :8222]
    GW -->|"/api/v1/students/**"| ST[Student Service :8090]
    GW -->|"/api/v1/schools/**"| SC[School Service :8070]
    SC -.->|OpenFeign call, via Gateway| GW

    CFG[Config Server :8888] -.->|supplies config| GW
    CFG -.->|supplies config| ST
    CFG -.->|supplies config| SC
    CFG -.->|supplies config| DISC

    DISC[Discovery Server / Eureka :8761]
    ST -->|registers| DISC
    SC -->|registers| DISC
    GW -->|registers| DISC

    ST --> PGS[(students DB)]
    SC --> PGC[(schools DB)]

    ST -.->|trace| ZK[Zipkin :9411]
    SC -.->|trace| ZK
    GW -.->|trace| ZK
```

### Component responsibilities

| Component | Port | Responsibility |
|---|---|---|
| Config Server | 8888 | Centralized configuration for all services, served from local native config files |
| Discovery Server (Eureka) | 8761 | Service registry — services register themselves here and discover each other dynamically instead of using hardcoded addresses |
| API Gateway | 8222 | Single entry point for all client requests; routes to the correct backend service based on request path |
| Student Service | 8090 | Manages student records; persists to its own PostgreSQL database |
| School Service | 8070 | Manages school records; calls the Student service via OpenFeign (routed through the Gateway) to return a school with its enrolled students |

### Request flow example

A request to `GET /api/v1/schools/with-students/{id}` flows as:
1. Client → API Gateway
2. Gateway routes to School Service
3. School Service queries its own database for the school
4. School Service makes an OpenFeign call back through the Gateway to the Student Service to fetch enrolled students
5. School Service merges both results and returns a combined response
6. The entire flow is captured as a single trace in Zipkin, showing each hop and its latency

---

## Getting started

### Prerequisites
- Java 21
- Maven
- Docker Desktop (running)

### 1. Start the infrastructure
```bash
docker-compose up -d
```
This starts PostgreSQL, pgAdmin (`localhost:5050`), and Zipkin (`localhost:9411`).

### 2. Create the required databases
```bash
docker exec -it postgresql psql -U alibou -c "CREATE DATABASE students;"
docker exec -it postgresql psql -U alibou -c "CREATE DATABASE schools;"
```

### 3. Start each service, in this exact order
Startup order matters — later services depend on earlier ones being available.

```bash
# 1. Config Server (must be first)
cd config-server && ./mvnw spring-boot:run

# 2. Discovery Server
cd discovery && ./mvnw spring-boot:run

# 3. Student Service
cd student && ./mvnw spring-boot:run

# 4. School Service
cd school && ./mvnw spring-boot:run

# 5. API Gateway (must be last)
cd gateway && ./mvnw spring-boot:run
```

Confirm everything registered correctly at the Eureka dashboard: `http://localhost:8761`

### 4. Try it out

**Create a school:**
```bash
curl -X POST http://localhost:8222/api/v1/schools \
  -H "Content-Type: application/json" \
  -d '{"name": "Test School", "city": "Bengaluru"}'
```

**Create a student:**
```bash
curl -X POST http://localhost:8222/api/v1/students \
  -H "Content-Type: application/json" \
  -d '{"firstName": "Test", "lastName": "Student", "email": "test@example.com", "schoolId": 1}'
```

**Fetch a school with its students (triggers the Feign call):**
```bash
curl http://localhost:8222/api/v1/schools/with-students/1
```

**View the trace:**
Open `http://localhost:9411`, click **Run Query**, and select the most recent trace to see the full request path across services.

---

## Notes on design decisions

- **Config Server in native mode**: configuration files are served from the Config Server's own classpath rather than a separate Git repository, keeping local setup simpler at the cost of not supporting dynamic config reloads without a restart.
- **School → Student communication routed through the Gateway** rather than direct service-to-service calls: keeps all inter-service traffic observable and traceable through a single entry point.
- **JDK compatibility**: this project originally targeted an older Lombok version incompatible with newer JDKs (21+); the `pom.xml` files pin Lombok `1.18.32` explicitly to resolve `NoSuchFieldError` compilation failures encountered on modern JDK toolchains.

---

## Acknowledgments

Based on the [springboot-3-micro-service-demo](https://github.com/ali-bouali/springboot-3-micro-service-demo) project by Ali Bouali, licensed under MIT. Adapted with Postgres port remapping to avoid local environment conflicts and Lombok version fixes for modern JDK compatibility.
