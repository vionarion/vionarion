<h1 align="center">Hi, I'm Vyacheslav Komissarov 👋</h1>
<h3 align="center">DevOps / DevSecOps Engineer · Kubernetes · CI/CD · Observability</h3>

<p align="center">
  <a href="https://t.me/workkvd"><img src="https://img.shields.io/badge/Telegram-@workkvd-26A5E4?style=for-the-badge&logo=telegram&logoColor=white" alt="Telegram"></a>
  <a href="mailto:vionarion@gmail.com"><img src="https://img.shields.io/badge/Email-vionarion@gmail.com-C56C21?style=for-the-badge&logo=maildotru&logoColor=white" alt="Email"></a>
  <img src="https://img.shields.io/badge/Open_to-remote_work-2EA44F?style=for-the-badge" alt="Open to remote work">
</p>

---

### 🧑‍💻 About me

- **6 years in DevOps**, from product teams to a major bank
- Moved **40+ services to Kubernetes** (Deckhouse) and cut deploy time **from 40 to 7 minutes**
- Highly available PostgreSQL with **Patroni**, secrets and access control with **Vault**, monitoring and alerting that wakes the right person
- Radio technician by education: I like it when software and hardware work together (**ESP32** projects)
- Building **KAI** (kaiagent.ru): a Telegram AI-agent service. I run its infrastructure and security myself: backups, monitoring, rollback on failed releases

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
  <img src="https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white">
  <img src="https://img.shields.io/badge/Go-00ADD8?style=flat-square&logo=go&logoColor=white">
  <img src="https://img.shields.io/badge/Bash-4EAA25?style=flat-square&logo=gnubash&logoColor=white">
</p>

### 📂 Featured projects

| Project | What it is |
|---|---|
| [devops-mcp](https://github.com/vionarion/devops-mcp) | Go MCP server that gives AI agents **read-only** access to infrastructure: systemd, logs, disk, Docker, backups, HTTP probes. Allowlist, no shell, secret redaction, eval harness for agents on incident scenarios, Prometheus metrics, CI |
| [docker-apps](https://github.com/vionarion/docker-apps) | My self-hosted apps on a VPS: Docker Compose behind Traefik with automatic HTTPS, healthchecks, memory limits, CI checks (compose validation + gitleaks secret scan) |
| [go-projects](https://github.com/vionarion/go-projects) | Go: URL shortener on Fiber + Redis (expiry, per-IP rate limit, distroless image, Docker Compose), stdlib JSON API; tests and CI with race detector, image build and gitleaks |
| [telegram-timer-bot](https://github.com/vionarion/telegram-timer-bot) | Telegram timer bot in Go: SQLite persistence (timers survive restarts), Prometheus metrics, healthchecks, graceful shutdown, distroless non-root read-only container, CI |
| AI assistant platform *(private)* | Self-hosted Telegram assistant: voice commands, scheduled agents, nightly cloud backups, automatic rollback of broken releases via systemd |
