# Sairam Karthik

**Software Engineer | Backend Systems & Applied AI**

I build reliable software systems and applied AI applications, with tests and measurements to back them up. My interests are distributed systems, backend engineering, ML infrastructure, retrieval-augmented generation (RAG) and privacy-aware AI.

I graduate in June 2027 and am looking for engineering opportunities in Japan.

[Portfolio](https://sairamkarthik.vercel.app) · [LinkedIn](https://www.linkedin.com/in/sairam-karthik-65b424291) · [Email](mailto:sairamkarthik2005@gmail.com) · Résumé: [English](https://sairamkarthik.vercel.app/assets/resume/resume-en.pdf) / [日本語](https://sairamkarthik.vercel.app/assets/resume/resume-ja.pdf)

## Featured projects

### [Event Analytics Platform](https://github.com/Karthik0000007/Event_Analytics_Platform)

[![CI](https://github.com/Karthik0000007/Event_Analytics_Platform/actions/workflows/ci.yml/badge.svg?branch=main)](https://github.com/Karthik0000007/Event_Analytics_Platform/actions/workflows/ci.yml)

End-to-end distributed event ingestion and analytics platform using Go, Kafka, PostgreSQL and React.

- **Reliable ingestion:** the API returns `202` only after Kafka has stored the event, and database writes are idempotent.
- **Failure handling:** transient errors are retried, and permanent ones go to a dead-letter queue.
- **Recovery:** in a repeatable demo, all 20 events sent during a database outage are stored, with no loss or duplicates.
- **Tests:** Go race tests, frontend tests and Docker end-to-end tests in CI. The dashboard is in English and Japanese.

<a href="https://github.com/Karthik0000007/Event_Analytics_Platform"><img src="https://raw.githubusercontent.com/Karthik0000007/Event_Analytics_Platform/main/docs/dashboard.png" width="480" alt="Event Analytics dashboard with event totals, a 24-hour timeline and recent events"></a>

[Architecture](https://github.com/Karthik0000007/Event_Analytics_Platform/blob/main/ARCHITECTURE.md) · [Failure demo](https://github.com/Karthik0000007/Event_Analytics_Platform#failure-demo-stop-the-database) · [日本語](https://github.com/Karthik0000007/Event_Analytics_Platform/blob/main/README.ja.md)

### [Synapse AI](https://github.com/Karthik0000007/synapse-ai)

[![CI](https://github.com/Karthik0000007/synapse-ai/actions/workflows/ci.yml/badge.svg?branch=main)](https://github.com/Karthik0000007/synapse-ai/actions/workflows/ci.yml)

Evidence-grounded, bilingual engineering knowledge retrieval: it answers "why did we decide this?" and cites the passage.

- **Retrieval:** RAG over Japanese and English documents, combining BM25 with Japanese word analysis and embeddings.
- **Verification:** quotes not found word for word in the source are discarded, and answers carry numbered citations.
- **Control:** a person approves each extracted decision, and PostgreSQL row-level security enforces access.
- **Quality:** backend, web and browser tests plus dependency audits in CI.

**Status:** pilot-ready for public or non-critical data. It has had no independent security review and is not production software.

<a href="https://github.com/Karthik0000007/synapse-ai"><img src="https://raw.githubusercontent.com/Karthik0000007/synapse-ai/main/docs/images/answer.png" width="480" alt="Synapse AI answering a question in Japanese with labelled statements and numbered sources"></a>

[Architecture](https://github.com/Karthik0000007/synapse-ai/blob/main/docs/architecture.md) · [Evaluation](https://github.com/Karthik0000007/synapse-ai/blob/main/docs/evaluation-report.md) · [Threat model](https://github.com/Karthik0000007/synapse-ai/blob/main/docs/threat-model.md) · [Production readiness](https://github.com/Karthik0000007/synapse-ai/blob/main/docs/production-readiness.md)

### [Risk Scoring System](https://github.com/Karthik0000007/Risk_Scoring_System)

[![CI](https://github.com/Karthik0000007/Risk_Scoring_System/actions/workflows/ci.yml/badge.svg?branch=main)](https://github.com/Karthik0000007/Risk_Scoring_System/actions/workflows/ci.yml)

Machine-learning SMS spam risk scoring and inference service.

- **Model:** TF-IDF and logistic regression. Precision 1.00, recall 0.75 and F1 0.86 on 1,115 held-out messages.
- **Serving:** FastAPI with readiness checks and a keyword fallback that marks its responses as degraded.
- **Operations:** Prometheus metrics, Docker and Kubernetes manifests.
- **Load test:** p95 of 42 ms at 10 concurrent requests on a laptop, and 58 ms in Docker, which misses the 50 ms target.

**Limits:** it misses about one spam message in four, and it is not a general phishing detector.

[Design decisions](https://github.com/Karthik0000007/Risk_Scoring_System/blob/main/design/architecture-decisions.md) · [Performance](https://github.com/Karthik0000007/Risk_Scoring_System#performance) · [日本語](https://github.com/Karthik0000007/Risk_Scoring_System/blob/main/README.ja.md)

### [AI Japanese Learning App](https://github.com/Karthik0000007/AI-Japanese-Learning-App)

[![CI](https://github.com/Karthik0000007/AI-Japanese-Learning-App/actions/workflows/ci.yml/badge.svg?branch=main)](https://github.com/Karthik0000007/AI-Japanese-Learning-App/actions/workflows/ci.yml)

Self-hosted Japanese learning app with spaced repetition, Japanese-aware search and an optional local AI tutor.

- **Study:** SM-2 scheduling over about 8,000 words and 2,200 kanji, plus grammar and business Japanese.
- **Search:** kanji, kana, half-width and romaji input all find the same word.
- **Stack:** FastAPI, PostgreSQL and Docker, with an English and Japanese interface.
- **Tests:** API tests and Playwright browser tests in CI, including against the Docker build.

[Architecture](https://github.com/Karthik0000007/AI-Japanese-Learning-App/blob/main/ARCHITECTURE.md) · [日本語](https://github.com/Karthik0000007/AI-Japanese-Learning-App/blob/main/README.ja.md)

## More engineering projects

These are prototypes, not production deployments.

- **[Mimamori](https://github.com/Karthik0000007/mimamori):** CI/CD supply-chain attack detection for GitHub organizations. Tested with scripted attacks in a sandbox organization.
- **[NexusCompute](https://github.com/Karthik0000007/NexusCompute):** multi-tenant AI job scheduling on Kubernetes. Tested on a local kind cluster with simulated GPUs.
- **[KAI](https://github.com/Karthik0000007/KAI):** offline, bilingual, voice-first AI wellness companion. Runs on a single computer and is not a medical device.

## Technical capabilities

**Languages**

![Python](https://img.shields.io/badge/Python-374151?style=flat-square&logo=python&logoColor=white) ![Go](https://img.shields.io/badge/Go-374151?style=flat-square&logo=go&logoColor=white) ![TypeScript](https://img.shields.io/badge/TypeScript-374151?style=flat-square&logo=typescript&logoColor=white) ![SQL](https://img.shields.io/badge/SQL-374151?style=flat-square)

**Backend and data**

![FastAPI](https://img.shields.io/badge/FastAPI-374151?style=flat-square&logo=fastapi&logoColor=white) ![PostgreSQL](https://img.shields.io/badge/PostgreSQL-374151?style=flat-square&logo=postgresql&logoColor=white) ![Kafka](https://img.shields.io/badge/Kafka-374151?style=flat-square&logo=apachekafka&logoColor=white)

REST API design

**AI and ML**

![scikit-learn](https://img.shields.io/badge/scikit--learn-374151?style=flat-square&logo=scikitlearn&logoColor=white) ![PyTorch](https://img.shields.io/badge/PyTorch-374151?style=flat-square&logo=pytorch&logoColor=white) ![FAISS](https://img.shields.io/badge/FAISS-374151?style=flat-square)

Embeddings, RAG and model evaluation. PyTorch is used in the [NexusCompute training workload](https://github.com/Karthik0000007/NexusCompute/blob/main/workloads/training/train.py) and FAISS in [KimochiBot](https://github.com/Karthik0000007/KimochiBot).

**Infrastructure**

![Docker](https://img.shields.io/badge/Docker-374151?style=flat-square&logo=docker&logoColor=white) ![Kubernetes](https://img.shields.io/badge/Kubernetes-374151?style=flat-square&logo=kubernetes&logoColor=white) ![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-374151?style=flat-square&logo=githubactions&logoColor=white) ![Prometheus](https://img.shields.io/badge/Prometheus-374151?style=flat-square&logo=prometheus&logoColor=white) ![Grafana](https://img.shields.io/badge/Grafana-374151?style=flat-square&logo=grafana&logoColor=white)

## Engineering practices

- **Testing:** unit, integration and end-to-end tests, run in CI.
- **Reliability:** fault injection, recovery tests, and latency and throughput benchmarks.
- **Backend design:** API design and database migrations.
- **Operations:** structured logs, metrics and dashboards.
- **Documentation:** architecture documents and [decision records (ADRs)](https://github.com/Karthik0000007/NexusCompute/tree/main/docs/adr).
- **Security and privacy:** [threat models](https://github.com/Karthik0000007/mimamori/blob/main/docs/threat-model.md) and data minimization.

I use AI coding tools, including Claude Code, across my projects. I set the goals, constraints and plan, and use automated tests and CI to check the results.

## Achievements

**TOMIDAI Global SciFrontiers, University of Toyama, Japan**

- **2025: Best Presentation Award, Gold (1st of 15 teams).** Team leader and presenter. We proposed a non-invasive wearable sweat sensor that uses machine learning to look for early signs of Parkinson's disease and type 2 diabetes. This was a research proposal, not a built device.
- **2026: Silver Award (2nd of 13 teams).** Adviser and presenter.

## Education and languages

- **B.Tech, Computer Science and Engineering**, SRM University-AP, India. Expected graduation: June 2027.
- **Japanese:** NAT-TEST 4Q (N4 equivalent), passed November 2026.
- **English:** professional working proficiency.

## Contact

[Portfolio](https://sairamkarthik.vercel.app) · [GitHub](https://github.com/Karthik0000007) · [LinkedIn](https://www.linkedin.com/in/sairam-karthik-65b424291) · [sairamkarthik2005@gmail.com](mailto:sairamkarthik2005@gmail.com)
