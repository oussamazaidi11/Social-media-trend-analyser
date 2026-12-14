# CI/CD with AWS and GitHub Actions — Implementation Plan

**Project:** Social-media-analyser
**Date:** 2026-12-12
**Scope:** Planning document only. No workflow YAML, Dockerfiles, application code, or AWS resources were created or changed.

> **Current state in one sentence:** this is a three-service Node/TypeScript scaffold (web, api, worker) with Dockerfiles and a development Compose file, but the application source is empty, there are no runtime dependencies, the CI workflow is empty, and the production Compose file is empty. CI/CD should therefore be built in stages: make the build/test/health baseline real, add GitHub Actions CI, then AWS infrastructure and staging deployment, then production with approval and rollback.

---

## 1. What the project is (analysis)

### 1.1 Inventory

| Path | What it is | Current state |
|---|---|---|
| `apps/web` | React + Vite frontend. `package.json` has Vite 8.4.1, `@vitejs/plugin-react` 6.3.1, and React/Node type packages. No runtime dependencies are declared (notably no `react`/`react-dom`). | All `src/*.tsx`, `index.html` are 0 bytes. `apps/web/dist/index.html` is 0 bytes. `npm run build` succeeds but produces an empty page. |
| `apps/api` | Node/TypeScript API skeleton: `app.ts`, `index.ts`, `config/db.ts`, `config/redis.ts`, controllers, routes, models, a queue file, services, and an error middleware. | All source files are 0 bytes. `dist/*.js` are 77-byte stubs. Dockerfile builds with `tsc` and runs `node dist/index.js`; `EXPOSE 5000`. No runtime dependencies. |
| `apps/worker` | Node/TypeScript background worker: `index.ts`, DB/Redis config, `scrape.job.ts`, `analyze.job.ts`, scraper and AI services. | All source files are 0 bytes. `dist/*.js` are 77-byte stubs. Dockerfile uses the same multi-stage pattern and runs `node dist/index.js`; no `EXPOSE`. No runtime dependencies. |
| `compose.yml` | Development/Compose setup: `api` on `3000:3000`, `web` on `8080:80` (nginx), `worker`; worker depends on api; api/worker set `NODE_ENV=production`. | No database, Redis, reverse proxy, volumes, healthchecks, `env_file`, or secrets. There are no DB/Redis endpoints, so the app would have nothing to connect to. |
| `compose.prod.yml` | Intended production Compose file. | 0 bytes — no production definition exists. |
| `infra/nginx/default.conf` | Intended nginx configuration. | 0 bytes. It is not copied by `apps/web/Dockerfile`, which uses the nginx default image configuration. |
| `.github/workflows/ci-cd.yml` | Intended CI/CD workflow. | 0 bytes — no pipeline is defined. |
| `.env`, `.env.example` | Local environment variables. | Both 0 bytes. No variable documentation. |
| `.gitignore` | Ignored files. | 0 bytes. There is no git repository in this folder. |
| `README.md` | Project documentation. | 0 bytes. |
| `apps/*/package.json` | Package manifests. | Dev dependencies only: TypeScript 7.0.2, `@types/node`, `@types/express`, `@types/react`, `@types/react-dom`, Vite 8.4.1, `@vitejs/plugin-react` 6.3.1. There are **zero** `dependencies`. Test scripts print “Error: no test specified” and exit 1. Build/typecheck scripts exist. Lockfiles exist and contain no runtime packages (verified: no express, react, pg, ioredis, or bullmq entries). |
| `apps/*/Dockerfile` | Multi-stage container builds: Node 22 Alpine builder/runtime for api/worker; Node builder plus nginx 1.27 Alpine for web. | Standard pattern: install with `npm ci`, build TypeScript/Vite, copy only runtime output. No non-root user, no `HEALTHCHECK`, and no graceful-shutdown/termination configuration. The API exposes 5000 while Compose maps 3000. |
| `apps/*/.dockerignore` | Excludes `node_modules`, `dist`, `.env`, logs, `.git`. | Present and reasonable. |
| `dist/` folders | Compiled output from empty sources. | Build artifacts, not source; should not be committed. |

### 1.2 Intended architecture (inferred from folders and container names)

```text
Browser
  |
  | HTTPS
  v
Web (React SPA served by nginx) ---- HTTP ----> API (Node/TypeScript)
                                                  |
                                                  +--> PostgreSQL (posts/trends)
                                                  |
                                                  +--> Redis (queues/cache)
                                                   ^
Worker (Node/TypeScript) --- consumes jobs ---     |
   |                                              |
   +--> scraper service                           |
   +--> AI analysis service -----------------------+
```

This is inferred from the folder names and Dockerfile targets, not from implemented code. The database engine, queue library, AI provider, scrape sources, and API contract are not defined because the configuration and source files are empty. The names suggest a dashboard of trends/hashtags, a scraper, and an AI analysis job.

### 1.3 What actually works today

- `npm run build` exits 0 in `apps/web`, `apps/api`, and `apps/worker`. This is **not** evidence of a working application: the web build produces a 0-byte `index.html`, and the API/worker compile empty source files into stubs.
- Lockfiles exist, so `npm ci` is reproducible once dependencies are declared.
- The Dockerfiles follow a normal multi-stage pattern. I did not run `docker build` in this pass, so image build and container runtime are unverified.
- There is no git repository, remote, branch history, or CI history yet.
- No AWS credentials or CLI were available in this environment, so no AWS resources were inspected.

### 1.4 Findings and gaps

| # | Finding | Evidence | Why it matters | Priority |
|---|---|---|---|---|
| 1 | No application code | Every `apps/*/src/**` file is 0 bytes | There is nothing to run or test. CI cannot validate behavior; the product is non-functional. | P0 |
| 2 | No runtime dependencies | `package.json` has only devDependencies; lockfiles contain no express/react/pg/ioredis/bullmq packages | A container can build and start but will fail as soon as it imports a library or tries to serve/queue. Adding code will break `npm ci`/build until dependencies are declared. | P0 |
| 3 | CI workflow is empty | `.github/workflows/ci-cd.yml` is 0 bytes | There is no pipeline, no status check, and no protection against bad merges. | P0 |
| 4 | No tests or lint setup | `npm test` exits 1 by design; no ESLint/Prettier/test-runner config | No quality gate. Regressions and type/runtime errors can reach deployment. | P0 |
| 5 | Production target is undefined | `compose.prod.yml` is 0 bytes; `compose.yml` has no database/Redis/env/volumes/healthchecks | There is no reliable deployment target and no dev/prod parity. Local Compose cannot run a real app either. | P0/P1 |
| 6 | Port and nginx inconsistency | API Dockerfile `EXPOSE 5000`; Compose maps `3000:3000` and sets `PORT=3000`; `infra/nginx/default.conf` is empty and unused by the web image | The actual listen port is undefined. Deep SPA routes would 404 without an SPA fallback, and there is no API proxy/CORS strategy. | P1 |
| 7 | Secrets/environment absent | `.env` and `.env.example` are empty; Compose has no `env_file`; no secret-manager plan | Easy to hardcode credentials or lose configuration. Production needs a deliberate secret strategy. | P1 |
| 8 | Dirty repository/artifacts | `dist` stubs and `node_modules` are present; `.gitignore` is empty; no git init | If git is initialized now, build artifacts and dependencies could be committed, making builds slower and noisier. | P1 |
| 9 | Container hardening gaps | Containers default to root; no `HEALTHCHECK`; no graceful stop/termination settings; worker shutdown behavior is undefined | Unclean shutdowns can drop jobs or requests; health checks are unavailable for orchestration/ALB. | P2 |
| 10 | Toolchain drift | TypeScript 7, Vite 8, and plugin-react 6 are very new; local Node is 20 while containers use Node 22 | Local and CI builds can differ. Versions should be pinned and verified in CI rather than assumed. | P2 |
| 11 | No observability, backups, or rollback path | Health route files exist but are empty; no alarms, dashboards, backup policy, or deployment strategy is defined | Slow diagnosis, data-loss risk, and no proven recovery path when a deployment fails. | P1 |
| 12 | Product/compliance risks | Social scraping plus AI analysis; no provider, rate-limit, privacy, or legal constraints defined | Platform terms, rate limits, PII handling, and AI/LLM costs can affect the architecture and budget more than infrastructure does. | P1 (business) |

### 1.5 What this means for the next step

- CI/CD can be designed now, but a pull-request gate that only runs empty builds would produce false confidence. The gate needs at least build, typecheck, tests, Docker build, and a runtime smoke check.
- Do not start with production deployment. Staging is what proves images, networking, secrets, migrations, and rollback work.
- Build once and promote the same immutable image digest through staging to production. Do not rebuild per environment.
- If application code is being built separately, run the baseline phase in parallel or hand off to that work. Do not let CI/CD block application development, but do not call the system production-ready without health checks, tests, and a rollback plan.

---

## 2. Target CI/CD architecture

### 2.1 Principles

- **Build once, promote immutable artifacts.** One image per service per commit, referenced by digest from staging to production.
- **GitHub Actions orchestrates; AWS runs the workload.** GitHub should not need long-lived AWS access keys.
- **Fail fast and require evidence.** A pipeline is only a gate if it runs real tests and runtime checks, not just `tsc`.
- **Separate staging and production.** Staging is automatic; production is a deliberate, approved step.
- **Make rollback boring.** Keep the previous known-good image and task definition; test the rollback before you need it.
- **Observe everything.** Logs, metrics, alerts, and deployment records from the first release.
- **Keep infrastructure as code.** Repetitive console changes are the main source of “works in staging, broken in production” incidents.

### 2.2 GitHub side

Recommended workflow layout:

| Workflow | Trigger | What it does | Gate / result |
|---|---|---|---|
| `ci.yml` | Pull request to `main` | Detect changes; install with `npm ci`; typecheck; lint; test; build web/api/worker; build all three Docker images without pushing; scan images/dependencies; publish a summary | Required status check. No AWS deployment. Fork PRs must not receive OIDC/AWS permissions. |
| `deploy-staging.yml` | Push to `main` after CI succeeds (chained job or `workflow_run`) | Build/push images to ECR with immutable tags; scan; record digests; run migrations; deploy staging services; wait for stability; run smoke tests; notify | Automatic. On failure, stop and keep the previous revision; alert. |
| `deploy-production.yml` | After successful staging, or manual dispatch with an approved digest | Approve in a GitHub Environment; deploy the **same staging digests** (no rebuild); run migrations; deploy production; smoke tests; check alarms; roll back on failure | Manual approval required. Production cannot silently auto-deploy. |

Design notes:

- Use a reusable workflow (or shared composite actions) for build/push/deploy so staging and production cannot drift apart. Pass environment-specific values through GitHub `vars`/`secrets`.
- Use GitHub Environments `staging` and `production`. Production should require reviewers. Store environment-specific AWS roles, cluster/service names, and domain values as variables; store any non-AWS secrets as secrets.
- GitHub OIDC: create an IAM OIDC provider for `token.actions.githubusercontent.com` and a deploy role per environment. The trust policy should be scoped to the repository and, ideally, the branch/environment. No static AWS access keys in GitHub.
- Permissions: `contents: read` plus `id-token: write` for AWS authentication. Avoid broader write permissions. Pin third-party actions to a trusted commit SHA or a tightly controlled major version; enable Dependabot for actions and npm.
- Concurrency: cancel superseded PR runs; do **not** cancel a deployment already in progress. Serialize deploys per environment.
- Path filters are useful for PR feedback, but be careful: a lockfile or shared configuration change should rebuild everything. On `main`, building all three images is simple and cheap enough; on PRs, build only what changed when that is practical.
- Record a deployment manifest: commit, branch, image digests, task-definition revisions, migration version, timestamp, and actor. This makes promotion and rollback auditable.
- Branch protection: require pull requests, reviews, and the CI check; block force pushes and direct writes to `main`.

### 2.3 AWS target

Recommended baseline: **ECS on Fargate** for api/web/worker, **Application Load Balancer** for public HTTP, **ECR** for images, **RDS for PostgreSQL**, **ElastiCache for Redis**, **Secrets Manager/SSM Parameter Store**, **CloudWatch**, and **GitHub OIDC** for deployment authentication.

```text
                         Internet
                            |
                    Route 53 / ACM (HTTPS)
                            |
                    Application Load Balancer
                     /                \
              Web target group     API target group
                    |                  |
             [web Fargate]       [api Fargate x2]
                    |                  |
                    +------> VPC private subnets
                                 |           |
                            [worker Fargate]  [RDS PostgreSQL]
                                    |             |
                                    +--> [ElastiCache Redis]
                                            |
                                     Secrets Manager / CloudWatch
```

| Component | Purpose | Notes |
|---|---|---|
| AWS account/region | Runtime home | Separate production/staging accounts if budget and organization allow; otherwise separate roles, clusters, and strong environment guards. Choose a region close to users; start single-region with multi-AZ inside it. |
| VPC/network | Isolation | Two Availability Zones. Public subnets for the ALB; private subnets for tasks, RDS, and Redis. NAT gateways or VPC endpoints for ECR, S3, CloudWatch, and Secrets Manager access; NAT is a recurring cost, so design it deliberately. |
| ECR | Image registry | One repository per service (api, web, worker) or one repository with clear names. Immutable tags, scan on push, lifecycle policy to limit old images, and pull through only if needed. |
| ECS/Fargate | Run api, web, worker | Separate services. api behind the ALB with at least two tasks for availability; web behind the ALB (or CloudFront if static); worker has no ALB. Use task definitions per environment, CloudWatch logs, secret injection, and Fargate capacity. Consider Fargate Spot for the worker later if retries/idempotency are solid. |
| ALB | Public entry point | HTTPS with an ACM certificate, HTTP-to-HTTPS redirect, target groups, health checks, and optional WAF. Use the ALB hostname for staging if there is no domain yet. |
| Route 53/ACM | DNS/TLS | Use a domain when available. Otherwise staging can use the ALB DNS name; production should have a proper hostname and certificate. |
| RDS | Relational data | PostgreSQL is the likely choice, but confirm the engine/version the application expects. Private, no public access, encryption at rest, automated backups/PITR, Multi-AZ in production, deletion protection. Security group allowed only from ECS tasks. |
| ElastiCache Redis | Queues and/or cache | Private and encrypted. If the worker uses BullMQ-style queues, Redis durability and failover matter: a lossy cache is not acceptable for jobs whose loss would be unacceptable. Multi-AZ in production; decide persistence/eviction policy explicitly. |
| Secrets Manager/SSM | Credentials and configuration | Database credentials, AI/API keys, scrape credentials, and any signing keys. Inject into ECS tasks at runtime; rotate where possible. Keep non-secret configuration in task definitions or SSM. Never put secrets in Docker build args or layers. |
| CloudWatch | Logs/metrics/alarms | Log groups per service with retention, service and infrastructure metrics, dashboards, and alarms. Optional distributed tracing (X-Ray/OpenTelemetry) later; start with structured logs and RED/queue metrics. |
| IAM | Least privilege | GitHub OIDC provider and a deploy role per environment (ECR push, ECS register/update, `iam:PassRole` for task roles, logs). Separate task roles for application permissions. Scope trust to the repository and environment. |
| WAF | Public HTTP protection | Optional at first; useful for rate limiting and bot management once the API is public. Adds cost and a layer to maintain. |

Deployment options worth deciding explicitly:

| Decision | Options | Recommendation |
|---|---|---|
| Runtime | ECS Fargate; EC2 with Docker Compose; AWS App Runner | ECS Fargate for api/web/worker. App Runner fits web/API but not a background worker well. EC2 Compose is simpler initially but shifts patching, scaling, and availability to you. |
| Database | RDS; Aurora; self-managed | RDS PostgreSQL at small scale; Aurora later if HA/scaling requirements justify it. Confirm the engine/version with the application. |
| Web delivery | Container behind ALB; S3 + CloudFront | Container for parity with the API and one deployment model. S3 + CloudFront can be simpler/cheaper for a purely static SPA, but then the API proxy/CORS design changes. |
| Deployment | Rolling; blue/green | Rolling first with ECS deployment circuit breaker and health checks. Add blue/green via CodeDeploy later if zero-downtime or easy instant rollback is a priority. |
| Migrations | In application startup; separate job; separate pipeline step | Separate one-off task before the service update, with backward-compatible expand/contract changes. Do not run migrations from every replica at startup. |
| Infrastructure | Terraform; AWS CDK; manual console | Terraform (or CDK if the team prefers TypeScript) in version control. Pick one and use the same tool for staging and production. |

### 2.4 Pipeline stages

| Stage | Trigger | What happens | Gate / failure behavior |
|---|---|---|---|
| 1. PR validation | Pull request to `main` | Install, lint, typecheck, test, build, Docker build (no push), dependency/image scans, summary | Required check. Merge blocked if any required check fails. No AWS/OIDC on fork PRs. |
| 2. Build and push | Push to `main` after CI | Build api/web/worker with buildx; tag with commit SHA (and semver/tag when applicable); push to ECR; scan; capture digests; optionally SBOM | Images must scan cleanly (or accepted risk documented). Record the digest that will be deployed. |
| 3. Deploy staging | After build on `main` | Run migration task; update api/web/worker task definitions to the new digests; wait for ECS stability; smoke test through the public/staging URL; check alarms; notify | If migration, health, or smoke fails: stop, keep the previous revision, alert. Automatic rollback if configured. |
| 4. Production promotion | After staging succeeds; manual approval | Deploy the **same staging digests**; run migrations; deploy production; smoke tests; alarm check; optional load/soak check | Approval required. On failure: roll back to the previous known-good image/task definition and alert. |
| 5. Post-deploy verification | After each deploy | Confirm logs, error rates, latency, queue health, and business smoke checks; record deployment | If alarms fire after a quiet period, treat as a failed deployment and roll back or investigate deliberately. |

Details that matter:

- **Image tags:** use the commit SHA as the primary immutable tag, add a human-readable branch/version tag, and use semver only for releases. Avoid mutable `latest` for production; if used, treat it as a pointer, not the deployment source. ECR immutable tags prevent accidental overwrites.
- **Migrations:** run as a separate one-off ECS task before updating the service. Make them idempotent, versioned, and reviewed. Use expand/contract: add columns/tables first, deploy code that tolerates both old and new schema, then remove old structures in a later release. Never auto-run destructive “down” migrations during rollback. A failed migration should stop the pipeline before the running application is replaced.
- **Service update order:** sequence by dependency. Typically migrate, then api, then worker, then web, but confirm with the real data flow. api needs health checks and at least two tasks for zero-downtime replacement; worker should drain in-flight work and retry/failed-job handling; web can be replaced last. The pipeline should wait for each service to stabilize before moving on.
- **Smoke tests:** exercise the deployed URL, not `localhost` inside a container. Check HTTPS/redirects, web HTML and a static asset, API health/readiness, and one critical API/business operation. For the worker, check a heartbeat/queue metric or a controlled test job rather than assuming “container running” means “jobs are processed”.
- **Rollback:** redeploy the previous task definition/digest. ECS deployment circuit breaker can auto-roll back failed deployments, but do not rely on it alone. If the database schema changed, the previous application version must still be compatible; otherwise rollback is a forward-fix or a controlled restore, with data-loss review. Test the rollback in staging before production.
- **Promote, don’t rebuild:** production should reference the exact digests tested in staging. If a rebuild is unavoidable, it creates a new artifact and must pass staging again before production.
- **Timeouts and retries:** CI steps and smoke tests need explicit timeouts and bounded retries. A hung deploy should fail loudly, not sit indefinitely.

### 2.5 Configuration, secrets, and data

- Environments: local/Compose, staging AWS, production AWS. Use the same images with different configuration and secrets.
- Prefer runtime configuration over build-time values. If the web app needs an API URL, the cleanest option is an nginx reverse proxy on the same origin (`/api` to the API service), so one web image works in every environment and CORS is reduced. If a build-time `VITE_*` value is unavoidable, build per environment and accept that the image is not identical.
- Validate required configuration at startup and fail fast. List every variable in `.env.example` with placeholders and a short explanation; the current empty example gives no contract.
- Secrets: AWS Secrets Manager or SSM for production/staging; ECS secret injection; GitHub secrets only for CI-specific needs that cannot use OIDC. Keep secrets out of logs, images, build args, and commit history. The existing `.dockerignore` entries for `.env`/`.env.*` are a good start.
- Database: define the migration tool and strategy before the first schema change. There are no migration files or ORM configuration in the scaffold. Include backups, restore testing, and a clear forward-fix policy.
- Redis: decide whether it is a queue, cache, or both. If it carries jobs, durability/failover and eviction policy are correctness decisions, not just performance settings. Monitor memory, evictions, and latency.
- Data handling: social media data may include personal content. Define retention, access, encryption, and deletion rules before production. This is especially important for scraping and AI processing.

### 2.6 Observability and operations

- **Health:** separate liveness (process is alive) from readiness (dependencies are usable). The ALB should use readiness; the orchestrator can use liveness. The health route files exist but are empty, so these endpoints are a prerequisite, not a given.
- **Logs:** structured JSON with a request/correlation ID; no secrets or unnecessary PII. Set retention (for example, 30 days in staging, longer in production if policy requires).
- **Metrics:** request rate, latency (p95/p99), 5xx/error rate, unhealthy targets, CPU/memory, RDS connections/storage/latency, Redis memory/evictions/latency, queue depth, job latency/success/failure/retries, and deployment duration.
- **Alarms:** ALB 5xx and target response time, unhealthy hosts, ECS task count below desired, RDS storage/connections, Redis evictions, queue backlog age, failed deployments, and a billing/cost budget alarm. Keep thresholds realistic and tune after a few days of data.
- **Dashboards:** one per service plus a small operational overview. Include business signals such as scraped items, analyses completed, and AI spend if applicable.
- **Runbook:** how to deploy, how to roll back, where secrets live, how to restart/resize the worker, how to restore the database, and what to check when the dashboard or queue is unhealthy.
- **SLOs:** define realistic targets after load testing (for example, availability and p95 latency for the dashboard). Avoid promising an unrealistic 99.99% for a small project; start with 99.5%-class availability and improve deliberately.

### 2.7 Security

- GitHub OIDC to AWS, scoped to the repository and environment; no long-lived AWS access keys.
- Least-privilege IAM for deploy and task roles. Separate roles for staging and production. Do not give the CI job more AWS permissions than it needs.
- Scan images on push and in CI; fail on newly found critical/high issues or document an accepted risk with an owner and date. Scan dependencies (`npm audit`/Dependabot).
- Branch protection, required reviews, required checks, and environment protection. Protect `main` and production secrets.
- TLS everywhere, security headers in nginx, restricted CORS origins, and rate limiting/WAF once public. Keep RDS/Redis private.
- Supply chain: pinned base images or regularly updated bases, pinned actions, optional SBOM/provenance, and a process for updating dependencies.
- Compliance: review scraping terms, robots/rate limits, privacy/GDPR-like obligations, and AI provider data-retention terms before processing real user or public data.

### 2.8 Cost estimate (illustrative)

Rough monthly range for a small footprint in a typical region, excluding AI/LLM and scraping variable costs and data transfer:

| Item | Rough range | Notes |
|---|---:|---|
| Application Load Balancer | $16–25 | Fixed cost plus usage; a major part of a very small setup. |
| ECS Fargate (about 3–4 small tasks) | $30–60 | Example: 2 api tasks, 1 web, 1 worker at roughly 0.25 vCPU/0.5 GB. Prices vary by region/architecture. |
| RDS PostgreSQL (small single-AZ) | $15–30 | Includes storage/backups in a rough sense; Multi-AZ roughly doubles the database line. |
| ElastiCache Redis (small) | $12–20 | Multi-AZ/production adds cost. |
| ECR, CloudWatch, misc | $5–20 | Depends on image size, log volume, and retention. |
| NAT Gateway, if used | $32+ per AZ plus data | A common surprise; VPC endpoints or a single NAT for non-production can reduce this. |

**Indicative total:** roughly $80–170/month for a small single-AZ/non-production footprint, and roughly $150–300/month with Multi-AZ/HA production, before AI/scraping usage. These are planning estimates, not quotes; verify with the AWS Pricing Calculator for your region and usage. AI/LLM and scraping can dominate the bill, so set budget alarms and provider-side spend limits early.

Cost controls: Fargate Spot for the worker where safe, Graviton/arm64 images if compatible, Savings Plans/Reserved Instances after steady state, log retention limits, VPC endpoints instead of unnecessary NAT, scale-to-zero/stop services in non-production when idle, and separate budgets for staging/production.

---

## 3. Implementation plan

Estimates are for CI/CD and infrastructure work only. They exclude the time to write the application itself, which is currently absent.

| Phase | Objective | Work | Exit criteria | Effort |
|---|---|---|---|---|
| 0. Decisions and repo hygiene | Remove ambiguity; make the repo clean | Confirm AWS account/region/budget, domain, runtime target (ECS Fargate recommended), database/queue choices, web delivery, IaC tool, and production approval process. Initialize git if needed; add a real `.gitignore` (`node_modules`, `dist`, `.env`, logs, IDE files); remove committed build artifacts; commit lockfiles; set up branch protection. | Decisions recorded; repo clean and reproducible; no artifacts/deps accidentally tracked. | 0.5–1 day |
| 1. Build/test/health baseline | Make CI mean something | Implement/confirm health and readiness endpoints; add minimal unit/integration tests (pure logic, job handling with mocked scraper/AI, API with test services); add lint/format; fix Dockerfiles (non-root, healthchecks, ports, graceful shutdown, nginx SPA fallback/API proxy); fix Compose (database/Redis services or documented external endpoints, `env_file`, healthchecks, consistent ports, no misleading production mode in dev); define the migration approach. | `npm ci`, build, typecheck, lint, and tests pass locally and in CI; Docker images build; health endpoints respond; Compose can start a realistic stack (or external dependencies are clearly documented); migration path is defined. | 1–3 days plus application work |
| 2. GitHub Actions CI | Add a reliable PR gate | Create the PR workflow: install, lint, typecheck, test, build, Docker build without push, scans, summary, caching, concurrency, permissions, required check. Add Dependabot/action updates. | Every PR gets the required checks; failures block merge; fork PRs do not get AWS/OIDC; scans report; build results match `main`. | 1–2 days |
| 3. AWS foundation and first manual deploy | Stand up the target environment | Infrastructure as code for network, ECR, ECS cluster/services/task definitions, ALB, DNS/TLS, RDS, Redis, Secrets Manager, CloudWatch/alarms, IAM/OIDC. Configure GitHub OIDC deploy roles. Do a manual/break-glass deploy of one image to validate ECR pull, secrets, health checks, logs, and database/Redis connectivity before automating. | Staging stack deployed; tasks healthy; logs visible; secrets load; DB/Redis reachable; alarms exist; manual rollback works. | 3–5 days |
| 4. Staging CD | Automate safe delivery | Add the staging workflow: build/push, scan, record digests, run migration task, update services, wait for stability, smoke tests, notify. Add a tested rollback path (previous digest/task definition). Deploy from `main` automatically. | Merge to `main` updates staging automatically; smoke tests pass; a deliberate rollback is completed and documented; failures keep the old revision and alert. | 2–3 days |
| 5. Production hardening | Make production safe | Production AWS account/role/environment with approval; production database/Redis HA, backups, deletion protection, encryption; alarm thresholds; runbook; load/soak test; restore drill; security review; cost budget. Deploy the same digests tested in staging. | Production deploys through approval; rollback/restore drills pass; alarms tested; load test acceptable; secrets/least-privilege review complete; runbook exists. | 2–3 days |
| 6. Operate and optimize | Improve reliability/cost over time | Autoscaling, Spot worker if appropriate, Graviton/Savings Plans, log/trace tuning, dependency updates, incident postmortems, periodic rollback/restore drills, SLO review. | Reliability/cost review on a schedule; SLOs informed by real data; drills still passing. | Ongoing |

Phases 2 and 3 can overlap: CI can be built before AWS infrastructure exists, but deployment automation cannot be completed until the AWS foundation is in place. Phase 1 is the critical path if the application is not already buildable/testable.

### What to do first, in order

1. Decide and record the target architecture (ECS Fargate, PostgreSQL, Redis, containerized web), region, budget, domain, and who approves production.
2. Clean and initialize the repository: real `.gitignore`, remove `dist`, keep lockfiles, set branch protection.
3. Fix the baseline: health/readiness endpoints, minimal tests, lint, Dockerfile health/non-root/port consistency, nginx SPA fallback/API proxy, and Compose database/Redis configuration.
4. Add the PR CI workflow and run it on a throwaway pull request; make the required check blocking.
5. Build the AWS foundation with IaC and OIDC; do one manual deploy to validate the runtime before automating it.
6. Add staging CD with migrations, smoke tests, and a rehearsed rollback.
7. Add production approval and hardening: HA/backup/restore drills, load test, alarms, security review, cost budget.
8. Write the runbook and update this plan with actual timings and decisions.

### Inputs needed from you

- AWS account(s), region, monthly budget, and whether production should be a separate account.
- Repository remote/branch protection and who should approve production deployments.
- Domain/Route 53 usage, or whether staging can use an ALB hostname.
- Database engine/version and expected data/load; Redis managed (ElastiCache) vs self-hosted; queue durability requirements.
- Whether the web app should stay containerized behind an ALB or move to S3/CloudFront.
- AI/scraping providers, keys, rate limits, and any legal/privacy constraints.
- Whether application code and tests already exist elsewhere or must be built as part of this work.
- Timeline and whether staging and production must be separated from day one.

If these are not answered, the working assumptions are: one AWS account initially, one region close to users, ECS Fargate, PostgreSQL + ElastiCache Redis, containerized web behind an ALB, Terraform, automatic staging and approved production, and a small budget.

---

## 4. Risks and mitigations

| Risk | Impact | Mitigation |
|---|---|---|
| Empty app/tests make CI “green” but useless | False confidence; broken release | Do not treat build-only CI as final; require tests and smoke checks before production. Label temporary gates clearly. |
| Docker builds succeed but runtime fails (missing deps, wrong port, missing env) | Failed deployments/manual troubleshooting | Build Docker images in PR; run container smoke tests; standardize ports/config; validate startup dependencies. |
| Migration and app deploy are coupled | Old code breaks on new schema, or rollback is impossible | Expand/contract migrations; separate migration task; backward-compatible releases; no automatic destructive down-migrations. |
| Secret leakage (repo, logs, image layers) | Security/account compromise | OIDC, secret manager, secret injection, no build-arg secrets, `.dockerignore`, secret scanning, rotation. |
| Deployment causes outage | User impact, incident response | Rolling/blue-green with health checks and circuit breaker; staging validation; load test; rollback drill; alarm-based rollback criteria. |
| Worker jobs lost or duplicated | Missing analyses/inconsistent data | Durable queue/Redis config, retries with backoff, idempotency keys, dead-letter handling, graceful shutdown, monitoring. |
| AI/LLM or scraping costs explode | Budget overrun | Budget alarms, provider spend limits, caching/batching, per-run caps, cost dashboards, usage review. |
| Scraping violates platform terms or privacy rules | Legal/reputational/blocking risk | Prefer official APIs where possible; review terms/robots; rate-limit; data minimization/retention; legal review before production. |
| AWS cost overrun (ALB/NAT/RDS/Multi-AZ) | Higher bill | Right-size tasks, use Spot/VPC endpoints/endpoint policies, log retention, budgets/alarms, non-production scale-down. |
| Supply-chain compromise via actions/dependencies | Malicious code/deploy | Pin actions, least privilege, required reviews, dependency scanning, restrict fork PR permissions, audit deploys. |
| No git history/remote or accidental artifact commits | Untraceable changes, slow clones | Initialize/replace repo properly, `.gitignore`, commit lockfiles, review history before first push. |

---

## 5. Definition of done

CI/CD can be considered in place when:

- [ ] Pull requests run a meaningful required pipeline: install, lint, typecheck, test, build, Docker build, and scans; empty/build-only passes are not treated as release readiness.
- [ ] Images are built once, tagged immutably, scanned, stored in ECR, and deployed by digest; the same digest promoted from staging is used in production.
- [ ] Merging to `main` deploys staging automatically; production requires manual approval and uses the staging-tested artifacts.
- [ ] Migrations run safely before deployment, are backward-compatible, and have a tested forward-fix/rollback policy.
- [ ] A rollback drill has been completed and timed; previous images/task definitions are available.
- [ ] Secrets are not in the repository, logs, or images; AWS uses OIDC with least-privilege roles; environment protection is configured.
- [ ] Health/readiness endpoints, structured logs, metrics, dashboards, and meaningful alarms are in place; a runbook documents deploy/rollback/restore.
- [ ] Backups and a restore drill have been tested; Redis/queue durability is understood for job-critical workloads.
- [ ] A load/soak test has informed capacity and cost; budget alarms are set.
- [ ] Architecture, deployment, rollback, and troubleshooting documentation exists and matches reality.

Practical verification: open a pull request and see the checks block/fail appropriately; merge and watch staging deploy; run a smoke test through the public URL; intentionally deploy an older digest and confirm rollback; inspect CloudWatch logs/metrics; then perform a database restore/queue check in a controlled non-production drill.

---

## 6. Open questions

1. Should staging and production be separate AWS accounts, or one account with separate roles/clusters and environment approvals?
2. Which region and domain, and is there a budget ceiling?
3. Is ECS Fargate acceptable, or is there a preference for EC2/Compose or another managed runtime?
4. What database/queue technologies are intended (the scaffold only has empty config files), and what are the durability/load requirements?
5. Should the web app stay containerized, or is static hosting on S3/CloudFront preferred?
6. What AI/scraping providers and data-handling rules apply, and what are the expected costs?
7. Is the application code being built separately, or must the baseline include implementing it?
8. Who approves production, and what is the acceptable deployment/rollback window?

---

## Appendix: key files inspected

- Empty (0 bytes): all `apps/*/src/**` source, `apps/web/index.html`, `apps/web/dist/index.html`, `.github/workflows/ci-cd.yml`, `compose.prod.yml`, `infra/nginx/default.conf`, `.env`, `.env.example`, `.gitignore`, `README.md`.
- Present but minimal: `compose.yml`, three Dockerfiles, three `package.json` files, three `tsconfig.json` files, three `package-lock.json` files, three `.dockerignore` files, and stub `dist/*.js` files.
- Not present: git repository, migration files, test/lint configuration, infrastructure-as-code, AWS configuration, or any CI/CD content.
