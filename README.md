# MockAPILab

> Intelligent, stateful mock backend engine for modern frontend and full-stack development.

[![Backend](https://img.shields.io/badge/backend-Spring%20Boot%203.4%20%7C%20Java%2021-brightgreen.svg)](backend/)
[![Frontend](https://img.shields.io/badge/frontend-React%2018%20%7C%20TypeScript%20%7C%20Vite-blue.svg)](frontend/)
[![Architecture](https://img.shields.io/badge/architecture-Modular%20Monolith-orange.svg)](docs/architecture.md)
[![Database](https://img.shields.io/badge/database-PostgreSQL%2016%20%7C%20JSONB-blue.svg)](backend/src/main/resources/db/migration/)
[![State Store](https://img.shields.io/badge/state-Redis%207-red.svg)](backend/src/main/java/com/mockapilab/modules/runtime/state/)
[![Messaging](https://img.shields.io/badge/messaging-Apache%20Kafka%203.7-red.svg)](backend/src/main/java/com/mockapilab/modules/runtime/messaging/)
[![AI](https://img.shields.io/badge/AI-Gemini%20Contract%20Extraction-blueviolet.svg)](backend/src/main/java/com/mockapilab/modules/ai/)
[![OpenAPI](https://img.shields.io/badge/OpenAPI-3.x-brightgreen.svg)](docs/examples/sample-users-api.yaml)

<!-- TODO: Add the final Scenario Studio GIF or screenshot at docs/assets/scenario-studio.gif -->
![MockAPILab Scenario Studio](docs/assets/scenario-studio.gif)

---

## 1. What is MockAPILab?

**MockAPILab** is a developer productivity platform that transforms API contracts, OpenAPI specifications, informal natural-language API descriptions, or Spring Boot controller/model source code into a locally runnable, realistic, and stateful mock backend.

Unlike traditional static mock servers that return fixed JSON fixtures, MockAPILab provides a dynamic mock backend with realistic data, persistent runtime state, configurable failure scenarios, AI-assisted contract extraction, and contract drift detection.

### Key capabilities

- **OpenAPI Contract Ingestion:** Parses OpenAPI 3.x specifications in JSON and YAML into a canonical `NormalizedContract` representation.
- **AI-Assisted Contract Extraction:** Converts natural-language API descriptions and Spring Boot controller/model source code into candidate API contracts using Google Gemini, followed by deterministic validation.
- **Stateful Mock Runtime:** Executes realistic REST CRUD lifecycles with isolated state for each runtime instance.
- **Realistic Data Generation:** Produces deterministic, schema-aware mock data using seedable pseudo-random generation.
- **Interactive Scenario Engine:** Injects forced HTTP responses (`401`, `429`, `500`), bounded latency, and probabilistic failures without mutating underlying runtime state.
- **Redis-Backed Shared State:** Maintains live mutable mock data across application instances.
- **Asynchronous Generation:** Uses Apache Kafka to dispatch large mock collection generation jobs to background workers, returning `HTTP 202 Accepted`.
- **Contract Drift Detection:** Compares immutable contract versions and classifies semantic changes as breaking, non-breaking, or informational.
- **Observability:** Provides health checks, application metrics, correlation IDs, and request tracking.

## 2. The Problem It Solves

Modern development teams frequently face dependencies between frontend and backend workflows:

- **Backend Bottlenecks:** Frontend development is delayed while waiting for backend APIs to be designed and deployed.
- **Unrealistic Static Mocks:** Fixed fixtures cannot adequately simulate entity mutations, resource lifecycles, and schema validation.
- **Untested Failure Paths:** Testing application behavior against rate limits, server errors, and network delays requires configurable failure injection.
- **Contract Drift:** Changes between API specification versions can introduce breaking changes without being detected early.
- **Manual Data Seeding:** Creating realistic datasets manually is tedious, while synchronous generation of large collections can cause HTTP timeouts.

MockAPILab addresses these problems by providing a contract-driven, stateful mock backend that frontend and full-stack developers can use independently of production backend availability.

---

## 3. High-Level Architecture

MockAPILab follows a **Modular Monolith** architecture, keeping domain boundaries explicit while maintaining a single deployable backend application.

```mermaid
flowchart TD
    subgraph Client["Client Layer"]
        UI["React + TypeScript Dashboard"]
        DevApp["Frontend Application Under Development"]
    end

    subgraph Backend["MockAPILab Backend - Spring Boot 3"]
        API["REST and Management API"]
        Auth["Authentication and Security"]
        Project["Project Workspace"]
        Contract["Contract Ingestion and Normalization"]
        AI["Gemini AI Extraction and Validation"]
        Scenario["Scenario Engine and Failure Injector"]
        Runtime["Stateful Mock Runtime"]
        Generation["Asynchronous Generation Job Service"]
        Worker["Kafka Generation Worker"]
        Data["Deterministic Data Engine"]
        State["Runtime State Store Abstraction"]
        Drift["Contract Drift Detection"]
    end

    subgraph External["External Services"]
        Gemini["Google Gemini API"]
    end

    subgraph Messaging["Messaging"]
        Kafka["Apache Kafka - Generation Jobs"]
    end

    subgraph Infrastructure["Infrastructure"]
        PostgreSQL[("PostgreSQL - System of Record")]
        Redis[("Redis - Shared Runtime State")]
    end

    UI -->|"Management and configuration requests"| API
    DevApp -->|"Public mock API requests"| Runtime

    API --> Auth
    API --> Project
    API --> Contract
    API --> Runtime
    API --> Generation
    API --> Drift

    Contract --> AI
    AI --> Gemini

    Runtime --> Scenario
    Scenario --> PostgreSQL
    Runtime --> State

    Generation --> PostgreSQL
    Generation --> Kafka
    Kafka --> Worker
    Worker --> Data
    Worker --> State
    Worker --> PostgreSQL

    State --> Redis
```

### Architectural responsibilities

| Component | Responsibility |
|---|---|
| Authentication | JWT authentication, identity, and workspace authorization |
| Project Management | Project CRUD and ownership isolation |
| Contract Engine | OpenAPI parsing, normalization, and versioned storage |
| AI Engine | Gemini-powered contract extraction and deterministic validation |
| Scenario Engine | Runtime behavior policies and failure injection |
| Mock Runtime | Dynamic route dispatch, validation, and stateful REST execution |
| Data Engine | Deterministic schema-aware mock data generation |
| Generation Worker | Asynchronous background collection generation |
| Runtime State Store | Redis-backed shared state with an in-memory testing implementation |
| Drift Engine | Semantic comparison and classification of contract changes |

---

## 4. Key Capabilities and Module Boundaries

### 4.1 Modular Monolith Package Layout

```text
com.mockapilab/
├── common/             # Shared infrastructure, security, exceptions and logging
└── modules/
    ├── auth/           # Authentication, JWT and user identity
    ├── project/        # Project workspaces and ownership
    ├── contract/       # OpenAPI parsing, normalization, versions and drift
    ├── ai/             # Gemini-assisted contract extraction
    ├── scenario/       # Scenario management and failure injection
    └── runtime/        # Mock execution, state, data generation and Kafka jobs
```

Each module encapsulates its domain responsibilities while sharing infrastructure through the common layer.

### 4.2 Core Engineering Features

**1. Stateless JWT Security**
- BCrypt password hashing.
- JWT-based authentication.
- Server-enforced project ownership and workspace authorization.

**2. Canonical Contract Model**
- Normalizes OpenAPI 3.0/3.1 specifications from JSON and YAML.
- Supports local `$ref` resolution, nested schemas, parameters, request bodies, and responses.
- Separates external API specifications from runtime execution.

**3. Interactive Scenario Engine**
- Four-tier scenario precedence matching.
- `FORCE_STATUS`: Returns structured 4xx/5xx responses without mutating runtime state.
- `DELAY`: Injects bounded latency up to 30 seconds.
- `RANDOM_FAILURE`: Applies configurable probabilistic failures.
- Atomic execution-limit reservation using database compare-and-set updates.

**4. Gemini AI-Assisted Contract Extraction**
- Extracts candidate contracts from natural-language descriptions and Spring Boot source code.
- Uses a pluggable `AiProvider` abstraction.
- Applies deterministic validation and conversion before contract persistence.

**5. Dynamic Stateful Mock Runtime**
- Compiles normalized API paths into prioritized route matchers.
- Supports realistic REST CRUD operations.
- Enforces request-body and schema validation.
- Maintains isolated state per runtime instance.

**6. Redis-Backed Runtime State**
- Uses Redis Hashes for mutable entity storage.
- Uses Redis Sets for collection tracking.
- Supports atomic state operations.
- Retains an in-memory implementation for testing.

**7. Kafka-Powered Asynchronous Generation**
- Generation requests return `HTTP 202 Accepted`.
- Jobs are persisted in PostgreSQL.
- Kafka dispatches generation events to background consumers.
- Consumer-level idempotency protects terminal jobs against duplicate processing.

**8. Contract Drift Detection**
- Compares immutable contract versions.
- Performs deterministic semantic comparison.
- Supports cycle-safe recursive schema traversal.
- Classifies changes as `BREAKING`, `NON_BREAKING`, or `INFORMATIONAL`.
- Assigns severity levels from `NONE` through `CRITICAL`.

---

## 5. API Reference

MockAPILab exposes REST APIs under `/api/v1` for platform management and `/mock/{runtimeId}/**` for public mock execution.

### Key endpoints

| Module | Method | Endpoint | Purpose |
|---|---|---|---|
| Authentication | `POST` | `/api/v1/auth/register` | Register a user |
| Authentication | `POST` | `/api/v1/auth/login` | Authenticate and obtain a JWT |
| Projects | `GET` | `/api/v1/projects` | List owned projects |
| Contracts | `POST` | `/api/v1/projects/{projectId}/contracts` | Ingest an OpenAPI contract |
| AI Extraction | `POST` | `/api/v1/projects/{projectId}/contracts/ai-extract` | Extract a contract using Gemini |
| Runtimes | `POST` | `/api/v1/projects/{projectId}/contracts/{contractId}/versions/{versionNumber}/runtime` | Start a mock runtime |
| Scenarios | `POST` | `/api/v1/projects/{projectId}/runtimes/{runtimeId}/scenarios` | Create a failure scenario |
| Drift Detection | `POST` | `/api/v1/projects/{projectId}/contracts/{contractId}/drift` | Analyze contract version drift |
| Data Generation | `POST` | `/api/v1/projects/{projectId}/runtimes/{runtimeId}/data/generate` | Queue asynchronous generation |
| Mock Gateway | `ALL` | `/mock/{runtimeId}/**` | Execute stateful mock API requests |

All management endpoints enforce authentication and workspace ownership where applicable. The public mock gateway is accessible without management authentication.

**Complete API documentation:** Start the backend and open [Swagger UI](http://localhost:8080/swagger-ui.html).

---

## 6. Technology Stack

| Layer | Technologies | Purpose |
|---|---|---|
| Core Backend | Java 21, Spring Boot 3.4, Maven | Modular backend and REST API |
| Security | Spring Security 6, JJWT 0.12, BCrypt | Authentication and authorization |
| Contract Engine | Swagger Parser 2.1, Jackson YAML, SpringDoc | OpenAPI parsing, validation and normalization |
| AI Engine | Google Gemini API, Spring `RestClient` | AI-assisted contract extraction |
| Scenario Engine | AntPathMatcher, Caffeine, Atomic CAS Updates | Scenario matching, caching and execution limits |
| Database | PostgreSQL 16, Spring Data JPA, Hibernate JSONB | Relational persistence and contract storage |
| State Store | Redis 7, Spring Data Redis | Shared mutable mock state |
| Event Streaming | Apache Kafka 3.7 (KRaft), Spring Kafka | Asynchronous generation jobs |
| Data Engine | Seedable PRNG, Curated Reference Sets | Deterministic realistic data generation |
| Migrations | Flyway | Versioned database schema management |
| Frontend | React 18, TypeScript, Vite, TailwindCSS | Developer dashboard and Scenario Studio |
| Infrastructure | Docker, Docker Compose | Local infrastructure |
| Observability | Spring Boot Actuator, Micrometer, SLF4J MDC | Health, metrics and request correlation |
| Testing | JUnit 5, Mockito, MockMvc, H2 | Automated backend testing |
| Performance Testing | Grafana k6 | Concurrent load testing and latency analysis |

---

## 7. Performance Benchmarking

MockAPILab was load-tested using **Grafana k6** against the local Spring Boot backend to evaluate request throughput, latency distributions, and steady-state reliability.

### 500 Virtual User Benchmark

<details>
<summary><strong>Stage 12 — Historical best measured performance</strong></summary>

| Metric | Result |
|---|---:|
| Concurrent virtual users | 500 |
| Test duration | 3 minutes |
| Total HTTP requests | 249,053 |
| Throughput | **1,371.21 req/s** |
| Average latency | **74.27 ms** |
| p50 latency | 22.22 ms |
| p90 latency | 203.71 ms |
| p95 latency | **301.61 ms** |
| p99 latency | 596.50 ms |
| HTTP failures | 500 (0.201%) |
| Steady-state HTTP failures | **0** |

</details>

### Benchmark methodology

- Load generator: Grafana k6 2.4.0.
- Workload: Constant virtual users exercising four API endpoint groups.
- Target: Local backend at `127.0.0.1:8080`.
- Runtime: OpenJDK 23 with C2 compilation.
- Infrastructure: Local PostgreSQL, Redis, and Kafka services.
- Measurements: Request throughput, latency percentiles, HTTP failures, JVM utilization, PostgreSQL CPU, and HikariCP connection-pool metrics.

### Important benchmark notes

- These are local benchmark measurements, not production deployment results.
- The 500 startup connection-refusal failures occurred during the initial connection burst; no steady-state HTTP failures were recorded.
- Stage 12 represents the historical best measured throughput. Later optimization experiments produced different results under different runtime and host conditions.
- Results are specific to the tested workload and environment and should not be interpreted as guaranteed production capacity.

---

## 8. Design Decisions and Trade-offs

### 8.1 Modular Monolith Instead of Microservices

**Decision:** Keep the backend as a modular monolith with explicit domain boundaries.

**Rationale:**
- The platform has closely related domains: contracts, projects, scenarios, runtime execution, and generation.
- A single deployable application reduces infrastructure and operational overhead.
- Domain-level package separation maintains code ownership and boundaries without introducing network calls between tightly coupled components.
- Independent services would add deployment, service discovery, distributed tracing, and network-failure complexity without a demonstrated need.

**Trade-off:** Modules share one deployment and runtime lifecycle. If independent scaling or deployment becomes necessary, individual domains may need to be extracted later.

### 8.2 Atomic Compare-and-Set Instead of Distributed Locks

**Decision:** Use conditional database updates for scenario execution limits.

**Rationale:**
- Multiple concurrent requests may attempt to consume the same scenario execution allowance.
- An atomic database update reserves an execution only when the configured limit has not been reached.
- PostgreSQL provides the required atomicity without introducing a separate distributed lock manager.
- The approach avoids lock acquisition, lease expiration, and lock recovery complexity.

**Trade-off:** Execution-limit enforcement still requires database coordination. The atomic update can become a database access cost under high concurrency.

### 8.3 Kafka for Asynchronous Generation

**Decision:** Dispatch large mock data generation jobs through Apache Kafka instead of processing them synchronously inside HTTP requests.

**Rationale:**
- Large generation workloads should not keep client HTTP connections open.
- The API persists a durable job and returns `HTTP 202 Accepted`.
- Background workers process generation events independently of request handling.
- Job status and metadata remain available through PostgreSQL.
- Consumer-level idempotency protects completed and failed jobs from duplicate processing.

**Trade-off:** Kafka introduces infrastructure, message handling, and eventual-consistency considerations. It is justified for workloads that benefit from decoupled background processing.

### 8.4 Redis for Shared Runtime State

**Decision:** Keep live mutable mock entities in Redis while PostgreSQL remains the system of record for platform metadata and durable jobs.

**Rationale:**
- Mock runtime reads and writes are frequent and state-oriented.
- Redis Hashes support entity-level operations, while Sets maintain collection indexes.
- Shared Redis state allows multiple application instances to access the same runtime data.
- An in-memory implementation keeps tests isolated from external state infrastructure.

**Trade-off:** Redis introduces an additional operational dependency and requires explicit handling of unavailable state storage.

### 8.5 Caffeine for Active Scenario Caching

**Decision:** Cache immutable active scenario snapshots in process memory using Caffeine.

**Rationale:**
- Scenario evaluation is on the mock request hot path.
- Repeated database reads for unchanged scenario configurations add avoidable overhead.
- Cache invalidation occurs after successful scenario mutations.
- Immutable snapshots reduce shared mutable-state complexity.
- Generation/version protection helps prevent stale in-flight cache loads from overwriting newer entries.

**Trade-off:** The cache is local to each application instance, so invalidation and consistency must be handled deliberately. It is not a replacement for PostgreSQL as the source of truth.

---

## 9. Completed Development Milestones

| Milestone | Scope | Status |
|---|---|---|
| M1 | Project Foundation and Modular Monolith | Complete |
| M2 | Identity, JWT Security and Project Management | Complete |
| M3 | Contract Ingestion and Normalization | Complete |
| M4 | Stateful Mock Runtime Engine | Complete |
| M5 | Deterministic Schema-Aware Data Generation | Complete |
| M6 | Redis-Backed Runtime State | Complete |
| M7 | Kafka and Asynchronous Generation Jobs | Complete |
| M8 | Gemini AI-Assisted Contract Extraction | Complete |
| M9 | Interactive Scenario Engine and Failure Injection | Complete |
| M10 | Semantic Contract Drift Detection | Complete |
| M11 | Observability, Automated Testing and Production Polish | Complete |

For implementation details and architectural decisions, see the [`docs/`](docs/) directory.

---

## 10. Quick Start (Local Development)

### Prerequisites

- Java 21+ (JDK 21 or higher)
- Maven 3.9+
- Node.js 20+ and npm
- Docker and Docker Compose

### Environment Configuration

Copy the example environment file:

```bash
cp .env.example .env
```

Configure the required environment variables, including `JWT_SECRET`. Configure `GEMINI_API_KEY` if AI-assisted contract extraction is required.

### Start Infrastructure

From the repository root:

```bash
docker compose -f infrastructure/docker-compose.yml up -d postgres redis kafka
```

### Run Backend Tests

```bash
cd backend
mvn clean test
```

### Start Backend

```bash
cd backend
mvn spring-boot:run
```

Backend endpoints:

- Health: `http://localhost:8080/actuator/health`
- Metrics: `http://localhost:8080/actuator/metrics`
- Swagger UI: `http://localhost:8080/swagger-ui.html`

### Run Frontend

In a separate terminal:

```bash
cd frontend
npm install
npm run dev
```

Frontend: `http://localhost:5173`

---

## Repository Structure

```text
MockAPILab/
├── backend/            # Spring Boot application
├── frontend/           # React + TypeScript dashboard
├── infrastructure/     # Docker Compose infrastructure
├── docs/               # Architecture, ADRs and examples
├── benchmarks/         # k6 scenarios and benchmark reports
├── .env.example        # Environment variable template
└── README.md
```

---

## License

See the repository for licensing information.

