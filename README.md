# Hey, I'm Shwetha 👋

I'm an MS Computer Science (AI) student at USC, graduating in May 2027. I build data pipelines, recommendation systems, and AI applications, with a focus on evaluation, useful products, and reliable software.

## 🧠 About Me

- 🎓 MS Computer Science (Artificial Intelligence) @ University of Southern California
- 💼 Forward Deployed Engineer @ USC Hospitality BDO: SQL reporting over 1.3M+ POS transactions per semester, reporting automation saving ~1 hr/day, and a Copilot Studio troubleshooting assistant in progress
- 💼 Previously: AI Engineer Intern @ Hyperionsoft, where I deployed a production drug-property prediction service on GCP Cloud Run, reduced cold-start latency 60%, and cut container size 83%
- 💼 Previously: Data Engineering Intern @ Cloud Destinations, building dbt models on Redshift, Python/SQL data-quality checks, and AWS Glue/S3 ETL pipelines
- 📍 Based in Los Angeles, CA

## 🔭 Projects

### Experiment Analyst

Human-in-the-loop LangGraph agent that investigates A/B-test validity, selects diagnostic checks, and revises its conclusions when cleaned data contradicts them. Reached **93% verdict accuracy (52/56)** on synthetic experiments with planted issues versus **38% (21/56)** for a same-model, single-call baseline; incorrectly called **0 of 40 flawed experiments** trustworthy. Kept statistics and verdicts deterministic, isolated untrusted notes in a tool-less reader, and bound publishing approval to the report hash. Safeguards checked through 61 guardrail checks, 19 unit tests, and 6 prompt-injection attacks.

*Python · LangGraph · FastAPI · DuckDB · Firestore · GCP Cloud Run · OpenAI API*

### [AI Macro-Tracking Agent](https://github.com/ss1705/macro-tracker-agent)

LLM meal-logging agent on live USDA data with **7 tools across 3 MCP servers** (1 custom), deployed on Cloud Run. Cut multi-food request latency up to **73% (25.7s → 6.9s)** by replacing per-call MCP server restarts with long-lived sessions. Benchmarked 4 LLM configurations, added provider failover with 11.9s recovery, and fixed hangs and a startup crash exposed by fault injection, with 81 tests.

*Python · LangGraph · FastAPI · MCP · GCP Cloud Run · Docker*

### [Self-Supervised Session-Graph Recommendation](https://github.com/CSCI-566-SBR/Self-Supervised-Session-Graph-Recommendation-with-SR-GNN)

Implemented and validated a PyTorch **SR-GNN baseline** with directed session graphs, gated message passing, attention-based readout, and full-catalog next-item ranking. Built a multi-seed experiment runner and executed **16 aligned GPU training runs** for SASRec and SR-GNN-DA on USC CARC across two datasets, evaluating each checkpoint under nine fixed corruption conditions. Contributed to a six-model team study spanning 69 training runs and 690 evaluation records, with checks for dataset integrity, ranking metrics, seed alignment, and protocol consistency. Self-supervision's effects were mixed across datasets and metrics.

*Python · PyTorch · Graph Neural Networks · Slurm · USC CARC*

### [Mood2Music](https://github.com/ss1705/Mood2Music) · [Live Demo](https://mood2-music.vercel.app)

Mood-aware music recommender over **11.9K tracks**, using FAISS retrieval and a CLAP audio + valence-energy reranker. Raised genre diversity **~48% over text-only at equal relevance** across 120 queries and roughly doubled valence-energy alignment. FastAPI backend with Modal GPU inference.

*Python · FastAPI · FAISS · CLAP · Modal*

### [Job Application Tracker](https://github.com/ss1705/job-tracker)

Self-hosted FastAPI + SQLite application that turns Gmail job emails into a tracked pipeline with scheduled sync, deadline extraction, and a digest, tracking **~100 applications from ~440 emails**, with 54 tests. A hybrid rule + LLM parser raised status accuracy from **55% to 85%** on 95 held-out emails, labeled blind against a frozen parser. An audit of ~2,300 emails uncovered 4 missed applications.

*Python · FastAPI · SQLite · Gmail API · pytest*

### [NYC Taxi Streaming Pipeline](https://github.com/ss1705/nyc-taxi-streaming-pipeline)

Replays **~3,000 historical NYC taxi trips** through Kafka (KRaft), PySpark Structured Streaming with 10s micro-batches, and DuckDB. Uses an explicit JSON schema and quality filters, with a three-layer dbt project, 5 passing tests, and a Railway-hosted Streamlit dashboard.

*Python · SQL · Kafka · PySpark · dbt · DuckDB · Streamlit*

### Proactive Personal AI Assistant

Designed and deployed with **Claude Code on the open-source Hermes framework**, delivering scheduled briefings, recaps, and meeting alerts over Telegram. Cloud Run connects privately to local Ollama/Gemma 4 inference through Tailscale. Designed cloud/local routing based on privacy, complexity, and context length; a **48-hour test** recorded 21 routing decisions (17 local, 2 cloud, 2 withheld for privacy). Implemented single-use, content-bound email approvals with recipient allowlisting and 10-minute expiry; caught all 10 deliberate safeguard breakages, backed by 15 automated tests and 61 adversarial requests.

*Python · GCP Cloud Run · Ollama · Gemma 4 · Tailscale · Telegram Bot API · Gmail API · Secret Manager*

### Plot Twist: Movie-Night Decision Engine

LangGraph supervisor with SQL, RAG, and summary workers, deployed on Cloud Run with inspectable state. Evaluated retrieval over **18.5K chunks from 3,015 films** using a 20-question RAGAS set, reaching 0.97 faithfulness and 0.95 context recall with either OpenAI or Gemini generating. Added provider failover and a circuit breaker; 13 injected faults exposed a swallowed error that I fixed so failures still return a streamed answer.

*Python · LangGraph · RAG · FastAPI · GCP Cloud Run*

## 🔬 Research

- **Task-Aware Orchestration for LLM Councils:** Research on task-aware LLM routing; built evaluation tooling for accuracy, latency, and cost across 12 LLMs, 5 benchmarks, and 4 routing policies on USC CARC HPC
- **SDOH Bias in LLM Clinical Responses:** Prompt-based bias evaluation across 3 LLMs and 5 SDOH conditions on 4 clinical dimensions (450 scored responses); presented at ShowCAIS 2026, USC

## 🛠️ Tech Stack

**Languages:** Python · SQL · Java · C++ · TypeScript · JavaScript  
**Frameworks & Libraries:** FastAPI · Flask · React · PyTorch · HuggingFace · Sentence-Transformers · CLAP · FAISS · LangGraph · pytest  
**Cloud & DevOps:** GCP (Cloud Run, Cloud Build, Firestore) · AWS (S3, Glue, Redshift) · Docker · Terraform · GitHub Actions CI/CD · Modal · Railway · Vercel  
**Data:** PostgreSQL · MySQL · SQLite · MongoDB · DuckDB · dbt · Kafka · PySpark · Streamlit  
**ML Training:** Graph Neural Networks · Slurm · USC CARC HPC  
**AI-Assisted Dev & Integrations:** Claude Code · OpenAI Codex · MCP

## 📚 Interests

- Retrieval, ranking, and recommendation systems
- Entertainment technology and music discovery
- Tool-use agents, multi-LLM orchestration, and reliable execution
- LLM evaluation, fairness, and bias

## 📫 Let's Connect

[LinkedIn](https://www.linkedin.com/in/shwetha-sada) · Feel free to explore my repos or reach out!
