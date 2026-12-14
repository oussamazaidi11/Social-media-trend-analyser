# Social Media Analyser — Tunisia Creator Intelligence Platform

An end-to-end platform that scrapes social media data, analyses audience engagement, and turns raw comments into actionable insights for **Tunisian content creators, UGC creators, and local brands**.

Global analytics tools struggle with **Tunisian Derja**: mixed Arabic script, French code-switching, and Arabizi (e.g. "chnowa el soum?"). This project is built to understand that language and turn it into content hooks, comment summaries, and sponsor-ready insights.

> **Status:** 🚧 In active development. See the [Roadmap](#roadmap).

---

## Demo

- **Live demo:** `TODO: add link`
- **Video walkthrough:** `TODO: add link`
- **Screenshots:** `TODO: add images in /docs/screenshots`

---

## Features

- **Multi-service monorepo**: separate REST API, background worker, and web dashboard.
- **Automated scraping and background jobs**: asynchronous data collection and analysis pipelines.
- **Tunisian comment intelligence**: sorts audience feedback into useful buckets:
  - Questions to answer
  - Product and price inquiries
  - Praise
  - Constructive criticism
- **Creator insights**: content hooks and sponsor-ready summaries.
- **Containerized setup**: multi-stage Dockerfiles and Docker Compose.
- **CI/CD to AWS**: GitHub Actions builds images, pushes to Amazon ECR, and deploys to Amazon EC2.
- **Planned AI upgrade**: LoRA/QLoRA fine-tuning on NVIDIA Brev GPUs for native Derja and Arabizi understanding, plus runtime RAG over fresh creator metrics.

---

## Architecture

```mermaid
flowchart LR
    U[Creator / Brand] --> W[Web Dashboard]
    W --> A[REST API]
    A --> DB[(Database)]
    A --> Q[[Job Queue]]
    Q --> K[Worker: scraping + AI processing]
    K --> DB
    K --> L[LLM / RAG layer]
    GH[GitHub Actions] --> ECR[Amazon ECR]
    ECR --> EC2[Amazon EC2]
```

> Update this diagram if your queue or database differs from the above.

### Services

| Service | Folder | Responsibility |
|---|---|---|
| API | `api/` | REST endpoints, auth, data access |
| Worker | `worker/` | Scraping, comment analysis, AI processing |
| Web | `web/` | Dashboard frontend |

### Repository structure

```
.
├── api/                  # REST API
├── worker/               # Background scraping and AI jobs
├── web/                  # Frontend dashboard
├── docker-compose.yml    # Local full-stack orchestration
├── .github/workflows/    # CI/CD pipeline
└── README.md
```

---

## Tech Stack

| Layer | Technology |
|---|---|
| Frontend | `TODO` |
| API | `TODO` |
| Worker | `TODO` |
| Database | `TODO` |
| Containers | Docker, Docker Compose |
| CI/CD | GitHub Actions |
| Cloud | AWS (ECR, EC2) |
| AI (planned) | LoRA/QLoRA, NVIDIA Brev, RAG |

---

## Getting Started

### Prerequisites

- Docker and Docker Compose
- Git
- `TODO: Node / Python versions`

### 1. Clone the repository

```bash
git clone https://github.com/<your-username>/<your-repo>.git
cd <your-repo>
```

### 2. Configure environment variables

```bash
cp .env.example .env
```

Fill in the values in `.env`:

| Variable | Description |
|---|---|
| `DATABASE_URL` | Database connection string |
| `API_PORT` | Port for the API |
| `TODO` | Add your other variables |

> Never commit `.env` or real credentials.

### 3. Run with Docker Compose

```bash
docker compose up --build
```

| Service | URL |
|---|---|
| Web dashboard | `http://localhost:TODO` |
| API | `http://localhost:TODO` |

---

## Deployment (AWS)

On every push to `main`, the GitHub Actions pipeline:

1. Builds the Docker images
2. Pushes them to **Amazon ECR**
3. Deploys the new version to **Amazon EC2**

**Required GitHub secrets:**

| Secret | Purpose |
|---|---|
| `AWS_ACCESS_KEY_ID` / `AWS_SECRET_ACCESS_KEY` | AWS credentials (use a least-privilege IAM user, or OIDC) |
| `AWS_REGION` | AWS region |
| `ECR_REPOSITORY` | ECR repository name |
| `EC2_HOST` / `EC2_SSH_KEY` | Deployment target |

---

## AI Roadmap

1. **Phase 1: LLM + RAG** (comment classification, hook generation, sponsor summaries)
2. **Phase 2: Labeled Derja dataset** (Arabic script, Arabizi, French mix)
3. **Phase 3: LoRA/QLoRA fine-tuning** on NVIDIA Brev, with before/after accuracy results

| Model | Accuracy on Derja test set |
|---|---|
| Baseline (no fine-tuning) | `TODO` |
| Fine-tuned | `TODO` |

---

## Roadmap

- [x] Monorepo with API, worker, and web
- [x] Dockerized setup
- [x] CI/CD to ECR and EC2
- [ ] Infrastructure as Code with Terraform
- [ ] Job queue between API and worker
- [ ] Monitoring and alerts (CloudWatch)
- [ ] LLM + RAG insights
- [ ] Derja dataset and fine-tuning
- [ ] Sponsor report export

---

## Data, Privacy and Responsible Use

- Respect each platform's terms of service. Prefer official APIs and creator-consented data where possible.
- Collect only what is needed and anonymize usernames in stored data.
- Do not use this project to profile or harass individuals.

---

## Contributing

Issues and pull requests are welcome. Please open an issue first to discuss major changes.

