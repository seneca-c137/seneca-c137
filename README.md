<h1 align="center">Kishore P</h1>

<p align="center">
  <strong>Computer Science Student · Distributed Systems &amp; Secure Software</strong>
</p>

<p align="center">
  I study how distributed systems handle uneven workloads, duplicate messages, and competing priorities.
</p>

## About Me

I am a computer science student interested in how software architecture, runtime behavior, resource constraints, and distributed coordination affect real systems.

I enjoy tracing behavior through source code, separating implemented functionality from planned work, and measuring claims with reproducible tests and experiments.

## Tech Stack

**Languages** &nbsp; ![Java](https://img.shields.io/badge/Java-21-ED8B00?style=flat-square&logo=openjdk&logoColor=white) ![Rust](https://img.shields.io/badge/Rust-000000?style=flat-square&logo=rust&logoColor=white) ![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white) ![Shell](https://img.shields.io/badge/Shell-121011?style=flat-square&logo=gnubash&logoColor=white)

**Build & Testing** &nbsp; ![Maven](https://img.shields.io/badge/Maven-C71A36?style=flat-square&logo=apachemaven&logoColor=white) ![JUnit 5](https://img.shields.io/badge/JUnit_5-25A162?style=flat-square&logo=junit5&logoColor=white) ![Cargo](https://img.shields.io/badge/Cargo-000000?style=flat-square&logo=rust&logoColor=white)

**Libraries** &nbsp; ![Serde](https://img.shields.io/badge/Serde-000000?style=flat-square&logo=rust&logoColor=white) ![Jackson](https://img.shields.io/badge/Jackson-000000?style=flat-square) ![psutil](https://img.shields.io/badge/psutil-000000?style=flat-square)

**Tools** &nbsp; ![Git](https://img.shields.io/badge/Git-F05032?style=flat-square&logo=git&logoColor=white) ![GitHub](https://img.shields.io/badge/GitHub-181717?style=flat-square&logo=github&logoColor=white)

## Featured Projects

**[Eventflow](https://github.com/seneca-c137/eventflow)**

I built Eventflow to explore how an order processor can prioritize urgent work while keeping older orders moving. It stores orders in PostgreSQL, gives overdue events a turn at dispatch, and sends event IDs through RabbitMQ to concurrent workers. A transaction keeps each order’s outcome unique even when a message arrives twice.

I use k6 to generate order traffic and Grafana to track JVM memory through Prometheus.

**Stack** · `Java 21` · `Spring Boot` · `PostgreSQL` · `RabbitMQ` · `Docker Compose` · `Prometheus` · `Grafana`

**[Revocation-Aware Access Control for RAG](https://github.com/seneca-c137/rag-revocation-research)**

I built a Java research prototype to study how document access stays current when user or role permissions change. It combines role and attribute checks, metadata filtering, and cached-document revalidation to exclude documents after access is revoked.

I evaluate retrieval and revocation behavior with seeded synthetic datasets and export audit records and experiment results for analysis. The prototype uses in-memory lexical retrieval.

**Stack** · `Java 21` · `Maven` · `JUnit 5` · `Jackson` · `Python` · `Matplo

## ![Open Source Contributions](https://img.shields.io/badge/Open_Source_Contributions-238636?style=for-the-badge)

- **[Spring Check — PR #15](https://github.com/Siddardha-CH/spring-check/pull/15)** · ✅ **Merged**  
  Added empty Java catch-block detection, tests, and documentation.

- **[Jenkins DORA Metrics Plugin — PR #92](https://github.com/jenkinsci/pipeline-dora-metrics-plugin/pull/92)** · ✅ **Merged**  
  Fixed the default dashboard date range to match the 30-day preset and added a regression test.

## Engineering Practices

- Trace edge cases through source code and reproduce behavior with focused tests.
- Test duplicate submissions, message redelivery, and priority scheduling with JUnit and real PostgreSQL and RabbitMQ services.
- Compare worker configurations under the same workload and check that each completed order has one committed outcome.
- Export raw observations and reproducibility metadata for repeatable analysis.
- Distinguish implemented functionality from planned architecture and research goals.
- Use Git branches and focused diffs to keep changes reviewable.

## GitHub Activity

[![GitHub Activity Graph](https://github-readme-activity-graph.ashutosh-dwivedi0710.workers.dev/graph?username=seneca-c137&bg_color=0d1117&color=58a6ff&line=58a6ff&point=ffffff&area=true&hide_border=true)](https://github.com/ashutosh00710/github-readme-activity-graph)


## Contact

**GitHub:** [github.com/seneca-c137](https://github.com/seneca-c137) · **Email:** [kishor.152007@gmail.com](mailto:kishor.152007@gmail.com)

---

<p align="center"><strong>Build carefully. Measure honestly. Improve continuously.</strong></p>
