<h1 align="center">Hi, I'm Vyacheslav Komissarov 👋</h1>
<h3 align="center">AI Agent Engineer · Agent infrastructure · LLM tooling · 6 years of DevOps</h3>

<p align="center">
  <a href="https://t.me/workkvd"><img src="https://img.shields.io/badge/Telegram-@workkvd-26A5E4?style=for-the-badge&logo=telegram&logoColor=white" alt="Telegram"></a>
  <a href="mailto:vionarion@gmail.com"><img src="https://img.shields.io/badge/Email-vionarion@gmail.com-C56C21?style=for-the-badge&logo=maildotru&logoColor=white" alt="Email"></a>
  <img src="https://img.shields.io/badge/Open_to-remote_work-2EA44F?style=for-the-badge" alt="Open to remote work">
</p>

---

### 🧑‍💻 About me

- I build **AI agents that do real work** (on-call, support, releases, lead intake) and the infrastructure that makes them safe to run
- **6 years in DevOps**, from product teams to a major bank: moved **40+ services to Kubernetes** and cut deploy time **from 40 to 10 minutes**. That background is why my agents come with read-only tools, permission checks, audit trails, backups and rollback
- Built **KAI**: a Telegram AI-agent service, now in a pilot with real users. I run its infrastructure and security myself
- Run my own Telegram assistant: voice commands, scheduled agents, automatic rollback of broken releases
- Radio technician by education: I like it when software and hardware work together (**ESP32**)
- Learning in public: English B1 → B2, LangGraph, agent evaluation

### 🛠 Tech stack

<p>
  <img src="https://img.shields.io/badge/Kubernetes-326CE5?style=flat-square&logo=kubernetes&logoColor=white">
  <img src="https://img.shields.io/badge/Helm-0F1689?style=flat-square&logo=helm&logoColor=white">
  <img src="https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white">
  <img src="https://img.shields.io/badge/Terraform-844FBA?style=flat-square&logo=terraform&logoColor=white">
  <img src="https://img.shields.io/badge/Ansible-EE0000?style=flat-square&logo=ansible&logoColor=white">
  <img src="https://img.shields.io/badge/GitLab_CI-FC6D26?style=flat-square&logo=gitlab&logoColor=white">
  <img src="https://img.shields.io/badge/Jenkins-D24939?style=flat-square&logo=jenkins&logoColor=white">
  <img src="https://img.shields.io/badge/Prometheus-E6522C?style=flat-square&logo=prometheus&logoColor=white">
  <img src="https://img.shields.io/badge/Grafana-F46800?style=flat-square&logo=grafana&logoColor=white">
  <img src="https://img.shields.io/badge/Loki-F5A800?style=flat-square&logo=grafana&logoColor=white">
  <img src="https://img.shields.io/badge/Vault-FFEC6E?style=flat-square&logo=vault&logoColor=black">
  <img src="https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white">
  <img src="https://img.shields.io/badge/Kafka-231F20?style=flat-square&logo=apachekafka&logoColor=white">
  <img src="https://img.shields.io/badge/Redis-DC382D?style=flat-square&logo=redis&logoColor=white">
  <img src="https://img.shields.io/badge/Nginx-009639?style=flat-square&logo=nginx&logoColor=white">
  <img src="https://img.shields.io/badge/Linux-FCC624?style=flat-square&logo=linux&logoColor=black">
  <img src="https://img.shields.io/badge/LangGraph-1C3C3C?style=flat-square&logo=langchain&logoColor=white">
  <img src="https://img.shields.io/badge/MCP-000000?style=flat-square">
  <img src="https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white">
  <img src="https://img.shields.io/badge/Go-00ADD8?style=flat-square&logo=go&logoColor=white">
  <img src="https://img.shields.io/badge/Bash-4EAA25?style=flat-square&logo=gnubash&logoColor=white">
</p>

### 📂 Featured projects

| Project | What it is |
|---|---|
| [agent-harness](https://github.com/vionarion/agent-harness) | A minimal AI agent harness in Go, built from scratch: provider interface with streaming, tool-calling loop with a step cap, file/shell tools confined to a workspace, permission policy (deny/allow/ask), resumable sessions, Docker, CI. Tested with a fake provider |
| [llm-gateway](https://github.com/vionarion/llm-gateway) | OpenAI-compatible LLM gateway in Go: model fallback chains, retries, per-key rate limits and daily/monthly cost caps, response cache, streaming, Prometheus + Grafana, load-tested, CI with Trivy |
| [incident-agent](https://github.com/vionarion/incident-agent) | Kubernetes incident agent: read-only MCP tools (namespace allowlist, redacted output), 15 reproducible failure scenarios including false leads and prompt injection, scored eval on two models with cost per run |
| [rag-ops](https://github.com/vionarion/rag-ops) | RAG over Kubernetes and Terraform docs: hybrid retrieval on pgvector, FastAPI, Prometheus metrics, quality gate in CI on 50 questions (hit@5 0.92, MRR 0.78) |
| [devops-mcp](https://github.com/vionarion/devops-mcp) | Go MCP server that gives AI agents **read-only** access to infrastructure: systemd, logs, disk, Docker, backups, HTTP probes. Allowlist, no shell, secret redaction, eval harness for agents on incident scenarios, Prometheus metrics, CI |
| [langgraph-oncall-agent](https://github.com/vionarion/langgraph-oncall-agent) | Incident-triage agent on LangGraph: tool-calling loop, human approval (`interrupt`/`Command(resume=...)`) before risky actions, SQLite checkpoints, optional Langfuse tracing, evaluated against real OpenRouter models -- Python companion to agent-harness (Go) |
| [go-projects](https://github.com/vionarion/go-projects) | Go: URL shortener on Fiber + Redis (expiry, per-IP rate limit, distroless image), stdlib JSON API; tests and CI with race detector and gitleaks |
| [telegram-timer-bot](https://github.com/vionarion/telegram-timer-bot) | Telegram bot in Go: SQLite persistence, Prometheus metrics, graceful shutdown, distroless non-root container, CI |
| [docker-apps](https://github.com/vionarion/docker-apps) | Self-hosted apps on a VPS: Docker Compose behind Traefik with automatic HTTPS, healthchecks, CI checks |
| [terraform-lab](https://github.com/vionarion/terraform-lab) | Terraform for a k3s lab and the same approach on AWS via LocalStack |
| KAI and AI assistant platform *(private)* | Production Telegram AI agents; self-hosted assistant with scheduled agents, nightly encrypted backups, automatic rollback |

