<a href="https://zakariaejaafari.github.io/en/">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/banner-dark.png">
    <img src="assets/banner-light.png" alt="Zakariae Jaafari, software engineer for Java backends, data platforms and AI. A metro-style map links five projects by the technologies they share: Kafka, Flink, MinIO, PostgreSQL, DuckDB, dbt and MotherDuck.">
  </picture>
</a>

I have delivered production software for public-sector and institutional clients for more than four years, with Java / Spring Boot, .NET, Angular and Mendix. I also build tested data pipelines and AI applications: RAG, LLM agents and the APIs around them.

**Open to Software Engineer and Data Engineer roles in French-speaking Europe.** Based in Rabat, Morocco. French and English fluent, Arabic native.

[![Portfolio](https://img.shields.io/badge/Portfolio-0B49D6?style=for-the-badge)](https://zakariaejaafari.github.io/en/)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge)](https://www.linkedin.com/in/jaafarizakariae/)
[![Email](https://img.shields.io/badge/Email-CF2318?style=for-the-badge)](mailto:zakariae.jaafari98@gmail.com)
[![CV in English](https://img.shields.io/badge/CV-English-10131C?style=for-the-badge)](https://zakariaejaafari.github.io/cv/Zakariae_Jaafari_CV_EN.pdf)
[![CV en français](https://img.shields.io/badge/CV-Fran%C3%A7ais-10131C?style=for-the-badge)](https://zakariaejaafari.github.io/cv/Zakariae_Jaafari_CV_FR.pdf)

## Selected projects

### [TransitPulse London](https://github.com/ZakariaeJaafari/transitpulse-london-ops-dashboard/tree/FirstUpload)

A London transport lakehouse. Tube status and weather go from public APIs to a MinIO lake, through Airflow, dlt and dbt, to a dashboard on MotherDuck. Live arrival predictions stream into Redpanda. It has run on my laptop and on an Azure VM built with Terraform.

**4** Airflow DAGs · **8** dbt models · **19** data tests · [Case study](https://zakariaejaafari.github.io/en/projects/transitpulse/)

<a href="https://zakariaejaafari.github.io/en/projects/transitpulse/"><img src="assets/transitpulse-dashboard.png" alt="TransitPulse dashboard with service disruption by Tube line and hourly rainfall in London"></a>

### [ChantiePro](https://github.com/ZakariaeJaafari/chantiepro)

An event-driven platform for managing construction sites. Each service owns its PostgreSQL schema, and changes travel between them as Kafka events, with an Angular 18 workspace on top.

**16** Spring Boot services on Java 21 · **6** shared libraries · **31** Flyway migrations · [Case study](https://zakariaejaafari.github.io/en/projects/chantiepro/)

### More data engineering

| Project | What it does | Built with |
|---|---|---|
| [NYC Taxi dbt Analytics](https://github.com/ZakariaeJaafari/data-analytics) | Star schema over 109 million source rows, with 34 tests in CI | dbt, DuckDB, SQL |
| [NYC Taxi ELT with Bruin](https://github.com/ZakariaeJaafari/DataPlatforme-Bruin) | One pipeline for local DuckDB and cloud MotherDuck, 6.4 million rows loaded | Bruin, PyArrow, MotherDuck |
| [Taxi Streaming with PyFlink](https://github.com/ZakariaeJaafari/Streaming-Kafka-PyFlink) | Hourly totals by event time that stay correct when rides arrive late | PyFlink, Redpanda, PostgreSQL |
| [NYC Taxi Orchestration](https://github.com/ZakariaeJaafari/Workflow-Orchestration) | Monthly loads that can be re-run without duplicates, 7.8 million rows verified | Kestra, PostgreSQL |
| [NYC Taxi Ingestion](https://github.com/ZakariaeJaafari/nyc-taxi-ingestion-pipeline) | Loads large files in fixed chunks so memory use stays flat | Python, pandas, Docker |

### Agentic RAG assistant

My LLM Zoomcamp project: hybrid search over pgvector and Elasticsearch, agents with function calling in LangGraph, a FastAPI service, and evaluation with Hit Rate, MRR and LLM-as-a-Judge. The code is not public yet.

## Skills

| | |
|---|---|
| **Backend** | Java 21, Spring Boot, Spring Cloud, .NET 8 / C#, FastAPI, REST / SOAP / OData, Kafka, Redis |
| **AI and LLMs** | RAG, LLM agents, LangChain, LangGraph, pgvector, Elasticsearch, vLLM, LLM evaluation, scikit-learn, PyTorch |
| **Data** | Airflow, dbt, dlt, Flink, Redpanda, Kestra, DuckDB, MotherDuck, PostgreSQL, SQL Server, Oracle |
| **Frontend and low-code** | Angular, React, Next.js, TypeScript, Mendix |
| **Delivery** | Docker, Kubernetes, Terraform, Azure, GitLab CI, GitHub Actions, Jenkins, Keycloak, JUnit, Mockito |

## Experience

- **Agence de Développement du Digital (ADD)**, Rabat, since September 2024. Full-stack engineer and Mendix consultant, freelance.
- **Inetum Morocco**, Rabat, 2022 to 2024. Software development engineer.
- **Beneva**, Québec, 2022. Data science and AI intern.
- **INSEA**, engineering degree in data and software engineering, with an AI exchange year at **Université Laval**.

**Certified:** [Astronomer AI Orchestration Fundamentals](https://www.credly.com/badges/b314e215-a53f-4d43-bb90-f3d4d1f730bd) (September 2026), Mendix Rapid Developer (January 2024)
