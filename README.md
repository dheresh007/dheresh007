## Dheresh Gajjala

GenAI Engineer and Full Stack Developer with 5+ years of experience building web applications and, more recently, LLM-powered products. My background is in Java and Spring Boot on the backend and React on the frontend; my current work focuses on applying large language models to real data workflows — retrieval-augmented generation, structured extraction, and AI-assisted data pipelines.

I tend to focus on the parts of a system that decide whether it survives production: data quality, failure handling, observability, and tests. An LLM feature that works in a demo but fails silently on bad input is not finished.

Based in Kansas City. Open to GenAI and full-stack roles.

### What I work with

- **GenAI:** OpenAI-compatible APIs, LangChain, RAG pipelines, embeddings and vector search, prompt design, structured JSON output
- **Backend:** Java, Spring Boot, Spring Security, Hibernate, REST APIs, microservices
- **Frontend:** React, TypeScript, JavaScript
- **Data:** Python, SQL, PostgreSQL, MySQL, MongoDB, Kafka, Airflow, Spark
- **Cloud & DevOps:** AWS, Docker, Kubernetes, GitHub Actions, Linux

### Selected work

**[ai-data-pipeline](https://github.com/dheresh007/ai-data-pipeline)** — ETL pipeline that cleans messy support-ticket exports, enriches each record with an LLM (category, sentiment, summary), and loads the result into SQLite with an insights report. The enrichment layer is provider-agnostic: any OpenAI-compatible endpoint works, with a deterministic offline fallback so a failed API call never loses a record. Cleaning is fully auditable — every fix is counted — and loads are idempotent. Python, standard library only, 16 tests.

**[rag-doc-qa](https://github.com/dheresh007/rag-doc-qa)** — Retrieval-augmented document Q&A built from scratch: paragraph-aware chunking with overlap and heading tracking, embeddings, a cosine-similarity vector store, and answers cited to the exact source section, with a refusal path when retrieval finds nothing relevant. Runs fully offline with a deterministic hashing embedder and extractive answerer; switches to any OpenAI-compatible embedding model and LLM via environment variables, with graceful fallbacks at every stage. Python, standard library only, 24 tests.

**[Online-Banking](https://github.com/dheresh007/Online-Banking)** — Full-stack banking application: account management, fund transfers, and transaction history, with role-based access control. Java, Spring Boot, React, MySQL.

### Currently

Building one focused AI project a week — RAG systems, agents, and LLM tooling — and publishing each one here with tests and documentation.

### Contact

GitHub: [@dheresh007](https://github.com/dheresh007)
