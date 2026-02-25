# 🧠 Cognitive Digital Twin Platform (CDTP)

> A structured, observable, and modular full-stack platform designed to simulate decision workflows using behavioral memory modeling and orchestrated reasoning pipelines.

---

## 📌 Vision

The **Cognitive Digital Twin Platform** is an engineering-driven system that models structured user behavior, builds contextual memory representations, and executes simulation workflows through a modular architecture.

Unlike typical AI-based applications, this platform prioritizes:

- ✅ **Clean Architecture** — Every layer has a clear boundary and responsibility
- ✅ **Modular Design** — Built to evolve without breaking existing contracts
- ✅ **System Observability** — Full visibility into system health and behavior
- ✅ **Evolution Strategy** — Designed for scale from monolith to microservices
- ✅ **Domain-Driven Structure** — Business logic owned by the domain, not the framework
- ✅ **Controlled AI Orchestration** — AI is a subsystem, not the foundation

> **AI is treated as a subsystem — not the foundation.**

The goal of this project is NOT to build the flashiest AI app.  
The goal is to **struggle in system design, scalability, and maintainability** — and come out knowing *why* things are built the way they are.

---

## 🎯 Goals

- Build a modular full-stack platform from low-level architectural design upward
- Apply **Clean Architecture** and **Domain-Driven Design (DDD)** principles rigorously
- Implement structured **behavioral memory modeling** for simulated cognition
- Orchestrate AI agents within a controlled simulation engine
- Introduce **observability, monitoring, and performance awareness**
- Design for future evolution: **Modular Monolith → Microservices**

---

## 🗺️ Architecture Overview

This system follows the **C4 Model** for documentation:

| Level | Description |
|-------|-------------|
| **C4 L1 – System Context** | The platform and its external actors (users, APIs) |
| **C4 L2 – Container** | Frontend, backend services, databases, message broker |
| **C4 L3 – Component** | Internal modules within backend services |
| **Sequence Diagram** | How simulation workflows execute step by step |
| **Deployment Diagram** | Local v1 deployment topology |

> Full diagrams are available in the `/docs` directory.

---

## 🏗️ Project Structure

```
digital-twin/
├── apps/                  # Frontend applications (Micro-Frontend)
├── services/              # Backend services (domain-driven)
├── infrastructure/        # Docker, Kubernetes, CI/CD configs
├── docs/                  # Architecture diagrams, ADRs, design docs
└── README.md
```

---

## 🔄 Development Phases

The platform is built in **5 incremental phases**, each designed to teach and enforce a specific engineering discipline before moving to the next.

---

### 🔵 Phase 1 — Architecture Discipline *(Most Important)*

> *"You learn architecture fundamentals deeply."*

This is the foundation phase. No distributed systems, no AI — just disciplined architecture.

| Milestone | Description |
|-----------|-------------|
| **Modular Monolith** | Start with a single deployable unit, domain-separated internally |
| **Clean Architecture** | Enforce strict layer separation: Domain → Application → Infrastructure → API |
| **Domain Separation** | Each domain owns its own models, logic, and repository contracts |
| **Testing** | Unit tests + integration tests from day one |
| **Structured Logging** | Consistent, structured logs (JSON) across all modules |
| **Metrics** | Baseline metrics exposed for observability |

**Key Mindset:** Get the structural discipline right before adding complexity.

---

### 🟣 Phase 2 — Distributed Thinking

> *"Now you think production-grade."*

With a solid foundation, the system is extended with distributed patterns.

| Milestone | Description |
|-----------|-------------|
| **Kafka** | Event-driven communication between domains |
| **Async Processing** | Decouple heavy operations from the request lifecycle |
| **Redis Caching** | Cache frequently accessed data at the service layer |
| **Resilience Patterns** | Circuit breakers, retries, timeouts |
| **Rate Limiting** | Protect services from abuse and overload |
| **Feature Flags** | Control feature rollout without redeployments |

**Key Mindset:** Think about what happens when services fail, lag, or overload.

---

### 🟠 Phase 3 — Micro-Frontend Architecture

> *"Now you understand frontend system design. Most backend devs ignore this."*

The frontend is decomposed into independently deployable domain-driven applications.

| Milestone | Description |
|-----------|-------------|
| **Domain-Driven MicroFEs** | Each frontend app corresponds to a business domain |
| **Independent Builds** | Apps are built and versioned independently |
| **Dynamic Loading** | Shell app dynamically loads remote MicroFE modules at runtime |
| **Shared UI Contract** | Design system and shared components governed by a contract |

**Key Mindset:** Frontend is not "just UI" — it's a distributed system too.

---

### 🤖 Phase 4 — AI Module *(Inserted Into Mature System)*

> *"AI becomes a complex domain problem inside a real system. That's powerful."*

AI is introduced as a **domain** — not glued on top. It lives inside a mature, structured codebase.

| Milestone | Description |
|-----------|-------------|
| **Memory Service** | Behavioral memory stored using `pgvector` (vector embeddings) |
| **Agent Runtime** | Modular AI agent execution engine |
| **Simulation Engine** | Runs decision workflows using contextual memory |
| **Feedback Loop** | System learns from simulation results |
| **Confidence Scoring** | Agents emit a confidence score per decision |

**Key Mindset:** AI without architecture is a prototype. AI inside architecture becomes a product.

---

### 📊 Phase 5 — Observability & Performance

> *"Now you're thinking like someone responsible for uptime. That's senior mindset."*

The final phase treats the system as a production service and measures it accordingly.

| Milestone | Description |
|-----------|-------------|
| **Prometheus** | Collect and store service-level metrics |
| **Grafana** | Dashboards for visualization and alerting |
| **Distributed Tracing** | Trace requests across services for latency debugging |
| **k6 Load Testing** | Simulate realistic load and find breaking points |
| **Bottleneck Analysis** | Profile and optimize identified hotspots |

**Key Mindset:** You can't improve what you can't measure.

---

## 🧰 Technology Stack

| Layer | Technology |
|-------|-----------|
| **Frontend** | Angular, Micro-Frontend (Module Federation) |
| **Backend** | Scala (Akka), Go, or Node.js (per service) |
| **Messaging** | Apache Kafka |
| **Cache** | Redis |
| **Database** | PostgreSQL + pgvector (for AI memory) |
| **Observability** | Prometheus, Grafana, OpenTelemetry |
| **Load Testing** | k6 |
| **Infrastructure** | Docker, Docker Compose (local), Kubernetes (future) |

---

## 🎓 Why This Project?

Most developers ask:
> *"What project looks impressive?"*

The better question is:
> *"What project forces me to struggle in system design, scalability, and maintainability?"*

**This one will.**

Building CDTP forces you to:

- **Think in layers** — Clean Architecture is not optional
- **Own your failures** — When Kafka fails or Redis is cold, you debug it yourself
- **Design for change** — Nothing is hardcoded to "this is how it is now"
- **Measure everything** — Gut feelings don't make it to production
- **Treat AI responsibly** — Not as magic, but as a domain with contracts

---

## 🚀 Getting Started

> *Work in progress — each phase will have its own setup guide.*

### Prerequisites

- Docker & Docker Compose
- Node.js (v18+) for frontend
- JDK 17+ (if using Scala/Akka backend)
- Python 3.11+ (for tooling scripts)

### Running Locally

```bash
# Clone the repository
git clone https://github.com/<your-org>/digital-twin.git
cd digital-twin

# Start infrastructure (Kafka, Redis, PostgreSQL)
docker-compose -f infrastructure/docker-compose.yml up -d

# Start backend services
# (see /services/<service-name>/README.md for service-specific instructions)

# Start frontend shell
cd apps/shell
npm install && npm run dev
```

---

## 📂 Documentation

| Document | Location |
|----------|----------|
| Architecture Decision Records (ADRs) | `/docs/adr/` |
| C4 Diagrams | `/docs/diagrams/` |
| API Contracts | `/docs/api/` |
| Phase Runbooks | `/docs/phases/` |

---

## 🤝 Contributing

This is a personal learning and engineering project. Contributions in the form of reviews, issue reports, or discussion are welcome.

---

## 📄 License

This project is for educational and personal development purposes.

---

<div align="center">
  <sub>Built with discipline, not shortcuts.</sub>
</div>
