<h1 align="center">Oleksandr Holikov</h1>
<p align="center"><b>System administrator, junior DevOps</b></p>
<p align="center">Kyiv, Ukraine 🇺🇦</p>

<p align="center">
  <img src="https://img.shields.io/badge/Linux-FCC624?style=flat-square&logo=linux&logoColor=black" />
  <img src="https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white" />
  <img src="https://img.shields.io/badge/Terraform-7B42BC?style=flat-square&logo=terraform&logoColor=white" />
  <img src="https://img.shields.io/badge/AWS-232F3E?style=flat-square&logo=amazonaws&logoColor=white" />
  <img src="https://img.shields.io/badge/GitHub_Actions-2088FF?style=flat-square&logo=githubactions&logoColor=white" />
  <img src="https://img.shields.io/badge/Prometheus-E6522C?style=flat-square&logo=prometheus&logoColor=white" />
  <img src="https://img.shields.io/badge/Grafana-F46800?style=flat-square&logo=grafana&logoColor=white" />
  <img src="https://img.shields.io/badge/Nginx-009639?style=flat-square&logo=nginx&logoColor=white" />
  <img src="https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white" />
  <img src="https://img.shields.io/badge/MySQL-4479A1?style=flat-square&logo=mysql&logoColor=white" />
</p>

---

I administer Linux systems and I'm building toward DevOps — not just running commands from a checklist, but actually understanding what's underneath.
Long-term I'm aiming at Platform/Infra Engineering — high-load, well-designed systems.

---

### 🛠️ Things I've actually built (more than once)

| Area | What I've done |
|---|---|
| **Infrastructure as Code** | Terraform-provisioned AWS infrastructure (EC2, RDS, Security Groups, Key Pairs) with remote state on S3 |
| **CI/CD** | GitHub Actions pipelines: lint → test → build → push to GHCR → deploy over SSH, triggered on every push |
| **Cloud** | AWS EC2 + RDS Postgres running side by side, deployed and updated through the same pipeline |
| **Monitoring** | Prometheus + Grafana + Alertmanager (email alerts) stacks from scratch, multiple times; Loki/Promtail for log aggregation |
| **Databases** | MySQL master↔replica replication set up and monitored (dual mysqld-exporter); AWS RDS Postgres in production use |
| **TLS/PKI** | Built a full PKI by hand with OpenSSL — Root CA → Intermediate CA → server cert |
| **Networking** | MikroTik/RouterOS (MTCNA track), WireGuard VPN server setup, NetworkManager/nmcli on Linux |
| **Containers** | Multi-stage Docker builds, Docker Compose with healthchecks for multi-service environments (app + DB + cache + monitoring) |
| **Backend** | NestJS/TypeScript APIs with TypeORM, Postgres, Redis caching |

---

### 📌 Featured project

**[Knossos](https://github.com/les-holikov/knossos)** — a DevOps portfolio project. The app itself (a small NestJS warehouse API) is deliberately simple; the point is everything around it: Docker, CI/CD, Terraform-managed AWS infrastructure, and cloud deployment.
