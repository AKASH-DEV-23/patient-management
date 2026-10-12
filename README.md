# Patient Management System


A microservices backend for managing patient records. Clients authenticate through an API gateway with JWT. Patient CRUD is handled by a dedicated service. Creating a patient triggers a billing-account request over gRPC and publishes a Kafka event that an analytics service consumes.


## Features


- JWT login and token validation (`auth-service`)
- API gateway with routing and a JWT check on patient routes (`api-gateway`)
- Patient create / list / update / delete with request validation and duplicate-email checks (`patient-service`)
- gRPC call to `billing-service` to create a billing account when a patient is created
- Protobuf-encoded `PATIENT_CREATED` events published to Kafka and consumed by `analytics-service`
- OpenAPI docs for the auth and patient services, exposed through the gateway
- REST Assured integration tests run against the gateway


## Technology Stack


| Area | Tools |
|---|---|
| Language / runtime | Java 21 (`patient-service` sets `java.version` 17; all Dockerfiles build and run on JDK 21) |
| Framework | Spring Boot 3.5.6 (`patient-service`: 3.5.5), Spring Cloud 2025.0.0 Gateway (WebFlux), Spring Security (auth-service only), Spring Data JPA |
| Database | PostgreSQL. H2 is a dependency of auth-service and patient-service but has no committed configuration (the H2 block in patient-service's properties is commented out). |
| Messaging / RPC | Apache Kafka (spring-kafka), gRPC + Protocol Buffers (`grpc-spring-boot-starter`) |
| Auth | JJWT 0.12.6, BCrypt |
| API docs | springdoc-openapi |
| Build / container | Maven (wrapper per service), multi-stage Dockerfiles |
| Testing | JUnit 5, REST Assured |


## Architecture


```
Client ──► api-gateway :4004
             ├─ /auth/**          ──► auth-service :4005 ──► PostgreSQL (users)
             └─ /api/patients/**  ──► patient-service :4000 ──► PostgreSQL (patients)
                (JwtValidation filter         │
                 calls auth /validate)        ├─ gRPC ──► billing-service :8001
                                              └─ Kafka topic "patient" ──► analytics-service
```


## Project Structure


```
patient-management/
├── api-gateway/          # Spring Cloud Gateway, routes + JWT filter (application.yml)
├── auth-service/         # Login / validate endpoints, users table seed (data.sql)
├── patient-service/      # Patient REST API, gRPC client, Kafka producer, seed data
│   └── src/main/proto/   # billing_service.proto, patient_event.proto
├── billing-service/      # gRPC server (billing_service.proto)
├── analytics-service/    # Kafka consumer (patient_event.proto)
├── integration-tests/    # REST Assured tests against the gateway (plain Maven project)
├── api-requests/         # IntelliJ HTTP client requests for auth and patient APIs
└── grpc-requests/        # IntelliJ gRPC request for billing-service
```


Each service is an independent Maven project. There is no parent POM and no docker-compose file.


## Getting Started


### Prerequisites


- Docker (to build and run the service images)
- JDK 21, only if you build or run services outside Docker
- PostgreSQL for `auth-service` and `patient-service`, which you start yourself
- A Kafka broker, which you also start yourself
- Maven, for `integration-tests` only. That module has no wrapper. The five services use `./mvnw` (`mvnw.cmd` on Windows).


### Build images


Each service has a multi-stage Dockerfile that builds the JAR inside the container. `mvn clean package` runs without `-DskipTests`, so each service's tests also run during the image build.


```bash
docker build -t auth-service      ./auth-service
docker build -t patient-service   ./patient-service
docker build -t billing-service   ./billing-service
docker build -t analytics-service ./analytics-service
docker build -t api-gateway       ./api-gateway
```


### Configuration


Database, Kafka, and inter-service addresses are **not** in the committed property files. Supply them at runtime as environment variables, for example with `docker run -e ...`. Starting the containers, the network, Postgres, and Kafka is manual; no compose file or scripts exist. The gateway routes to the hostnames `auth-service` and `patient-service`, so run all containers on one Docker network and use exactly those container names.


The variable names below are the standard Spring Boot environment-variable forms of the property keys used in the code. They are not defined anywhere in the repository.


| Service | Settings to supply |
|---|---|
| auth-service | `SPRING_DATASOURCE_URL`, `SPRING_DATASOURCE_USERNAME`, `SPRING_DATASOURCE_PASSWORD`, `SPRING_SQL_INIT_MODE=always` (runs `data.sql`, which creates the `users` table and seed user), `JWT_SECRET` (Base64-encoded HMAC key, **required**) |
| patient-service | `SPRING_DATASOURCE_*` and `SPRING_SQL_INIT_MODE=always` as for auth-service, plus `SPRING_KAFKA_BOOTSTRAP_SERVERS`, `BILLING_SERVICE_ADDRESS` (default `localhost`), and `BILLING_SERVICE_GRPC_PORT` (**set to `8001`**, the code defaults to 9001) |
| analytics-service | `SPRING_KAFKA_BOOTSTRAP_SERVERS` |
| api-gateway | `AUTH_SERVICE_URL`, e.g. `http://auth-service:4005` (**required**, no default) |


`SPRING_JPA_HIBERNATE_DDL_AUTO` is optional. Both `data.sql` scripts create their own tables.


### Ports


| Service | Port |
|---|---|
| api-gateway | 4004 |
| auth-service | 4005 |
| patient-service | 4000 |
| billing-service | 4001 (HTTP), 8001 (gRPC) |
| analytics-service | no `server.port` set (Spring default 8080) |


To run a single service outside Docker, set the same variables and run `./mvnw spring-boot:run` in the service folder. The gateway's routes use Docker hostnames (`auth-service`, `patient-service`), so gateway routing only works when those names resolve, for example inside the Docker network.


## Usage


All client traffic should go through the gateway at `http://localhost:4004`.


The seeded login user is defined in `auth-service/src/main/resources/data.sql`. The matching plain-text password appears in `api-requests/auth-requests/login.http`.


```bash
# 1. Log in. The response is {"token":"..."}
curl -X POST http://localhost:4004/auth/login \
  -H "Content-Type: application/json" \
  -d '{"email":"testuser@test.com","password":"YOUR_PASSWORD"}'


# 2. Call patient endpoints with the token
TOKEN="PASTE_JWT_HERE"
curl http://localhost:4004/api/patients -H "Authorization: Bearer $TOKEN"


curl -X POST http://localhost:4004/api/patients \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"name":"Jane Doe","email":"jane.doe@example.com","address":"1 Main St","dateOfBirth":"1990-01-01","registeredDate":"2025-01-01"}'
```


| Method | Gateway path | Notes |
|---|---|---|
| POST | `/auth/login` | Returns `{ token }`. Wrong credentials return 401. |
| GET | `/auth/validate` | 200 if the `Bearer` token is valid, 401 otherwise |
| GET | `/api/patients` | List patients |
| POST | `/api/patients` | Body: `name`, `email`, `address`, `dateOfBirth`, `registeredDate` (ISO dates) |
| PUT | `/api/patients/{id}` | Same body, `registeredDate` not required |
| DELETE | `/api/patients/{id}` | 204 |
| GET | `/api-docs/patients`, `/api-docs/auth` | OpenAPI JSON (no token needed) |


All `/api/patients/**` requests require `Authorization: Bearer <jwt>`. The gateway returns 401 without it.


Ready-made requests are in `api-requests/` (REST) and `grpc-requests/` (gRPC, `localhost:8001`) for the IntelliJ HTTP client. `login.http` stores the token in a `{{token}}` global variable.


## Testing


There are no unit tests for business logic. `patient-service`, `billing-service`, and `analytics-service` each have one `@SpringBootTest` `contextLoads()` test. `auth-service` and `api-gateway` have no tests.


```bash
cd patient-service && ./mvnw test      # likewise in billing-service / analytics-service
```


`integration-tests` contains `AuthIntegrationTest` (login success → 200 with a token, bad credentials → 401) and `PatientIntegrationTest` (login, then `GET /api/patients` → 200). They call `http://localhost:4004`, so the whole stack must already be running with seed data loaded:


```bash
cd integration-tests && mvn test
```


## Deployment


The only deployment artifacts are the per-service `Dockerfile`s. Each one builds with `maven:3.9.9-eclipse-temurin-21` and runs on `openjdk:21-jdk`. They produce one image per service and nothing more. Creating the network, starting PostgreSQL and Kafka, setting environment variables, and starting services in order are all manual steps. No Docker Compose, Kubernetes, or CI configuration exists.