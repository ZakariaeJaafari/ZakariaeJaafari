# Zakariae Jaafari

**Software Engineer · Data Engineering & AI — Java, Spring Boot, Kafka, Python.**

Portfolio: [zakariaejaafari.github.io](https://zakariaejaafari.github.io/en/) · [Français](https://zakariaejaafari.github.io/fr/) · [العربية](https://zakariaejaafari.github.io/ar/) · [LinkedIn](https://www.linkedin.com/in/jaafarizakariae/) · Rabat, Morocco — open to French-speaking Europe

I build Java 21 and Spring Boot systems — and I am building toward data engineering and applied AI on that base. Currently a freelance engineer at Agence de Développement du Digital (ADD), Morocco's national digital development agency. Mendix is one of the tools I use when a brief calls for it.

---

## What I work with

| | |
|---|---|
| **Languages** | Java 21, TypeScript, JavaScript, Python, SQL |
| **Backend** | Spring Boot 3, Spring Cloud (Gateway, Eureka, Config), Spring Security, Spring Data JPA, Hibernate |
| **Messaging & data** | Apache Kafka, PostgreSQL, Redis, Flyway, MinIO |
| **Front end** | Angular, Nx, NgRx Signal Store, RxJS, React, Angular Material, TailwindCSS |
| **Low-code** | Mendix — enterprise applications, custom widgets, Java and JavaScript actions |
| **Platform** | Docker, Docker Compose, GitHub Actions, GitLab CI, Maven, Nx |
| **Observability** | Prometheus, Grafana, Loki, Zipkin, Spring Boot Actuator |
| **Practices** | REST API design, OpenAPI, event-driven architecture, JWT/RBAC, Agile/Scrum, Git |

---

## Selected projects

### [ChantiePro](https://github.com/ZakariaeJaafari/chantiepro)

An event-driven construction management platform: **sixteen Spring Boot 3.3 services on Java 21** — thirteen business services behind a Spring Cloud Gateway, with a Eureka registry and a config server — plus six shared libraries carrying cross-cutting concerns.

Each service owns a private PostgreSQL schema and never reads another's tables. State changes that other parts of the system must react to are published as Kafka domain events, which is what keeps the audit and notification services fully decoupled from the services they observe. Angular 18 in an Nx monorepo on top, and Prometheus, Grafana, Loki and Zipkin underneath.

`Java 21` · `Spring Boot` · `Spring Cloud` · `Kafka` · `PostgreSQL` · `Redis` · `Angular` · `Docker`

### [NYC Taxi Ingestion Pipeline](https://github.com/ZakariaeJaafari/nyc-taxi-ingestion-pipeline)

A containerised ingestion job that streams multi-million-row taxi trip files into PostgreSQL in fixed-size chunks, so peak memory stays flat regardless of file size. Explicit dtype handling keeps schemas stable across chunks, and the image builds from a committed uv lockfile for reproducibility.

`Python` · `pandas` · `SQLAlchemy` · `PostgreSQL` · `Docker Compose`

### [Face Detection React App](https://github.com/ZakariaeJaafari/face-detection-react)

A small single-page app that detects a face in any image URL and overlays a bounding box, translating the API's normalised coordinates into CSS pixel offsets against the rendered element.

`React` · `JavaScript` · `REST API`

---

## Contact

Open to Software Engineer and Full-Stack roles, including data-platform and AI-adjacent teams.

[Portfolio](https://zakariaejaafari.github.io/en/) · [LinkedIn](https://www.linkedin.com/in/jaafarizakariae/) · [GitHub](https://github.com/ZakariaeJaafari) · [zakariae.jaafari98@gmail.com](mailto:zakariae.jaafari98@gmail.com)
