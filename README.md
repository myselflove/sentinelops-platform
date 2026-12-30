<div align="center">

# SentinelOps

### Self-Healing DevSecOps, Cloud Observability & Human-Gated AIOps Remediation Platform

[![CI Pipeline](https://github.com/myselflove/sentinelops-platform/actions/workflows/platform.yml/badge.svg)](https://github.com/myselflove/sentinelops-platform/actions/workflows/platform.yml)
![Author](https://img.shields.io/badge/Author-Love%20Kumar-0ea5e9?style=flat-square)
![Python](https://img.shields.io/badge/Python-3.11-3776AB?style=flat-square&logo=python&logoColor=white)
![LangGraph](https://img.shields.io/badge/LangGraph-8--Node%20Agent-10b981?style=flat-square)
![Kubernetes](https://img.shields.io/badge/Kubernetes-EKS%20%2B%20Argo%20CD-326CE5?style=flat-square&logo=kubernetes&logoColor=white)
![Terraform](https://img.shields.io/badge/IaC-Terraform-7B42BC?style=flat-square&logo=terraform&logoColor=white)

**Built & maintained by [Love Kumar](https://github.com/myselflove)**

</div>

---

## Overview

**SentinelOps** is an end-to-end DevSecOps and AIOps engineering platform designed around a strict safety principle: **AI should investigate and propose, never blindly mutate production.**

When a Kubernetes workload fails (such as an `OOMKilled` container), Prometheus and Alertmanager route the alert into an Amazon SQS FIFO queue. An 8-node **LangGraph** agent collects read-only Kubernetes and PromQL telemetry, strips secrets and PII, generates a structured Root Cause Analysis (RCA) via **Amazon Bedrock Nova Lite**, and validates the fix against a deterministic policy allowlist. An authenticated operator must then review the unified YAML diff via the **Operator CLI** (protected by AWS IAM STS identity checks and HMAC token verification) before a GitHub Pull Request is opened and reconciled by **Argo CD**.

---

## Architecture

![SentinelOps AWS EKS, GitOps & Human-Gated AIOps Architecture](public/assets/sentinelops-architecture.png)

### Incident-to-Remediation Pipeline

![SentinelOps AIOps Workflow](proof/architecture/aiops-workflow.jpg)

```mermaid
flowchart LR
    A[Pod OOMKilled / Alert] --> B[Prometheus & Alertmanager]
    B --> C[Amazon SQS FIFO + DLQ]
    C --> D[LangGraph 8-Node Agent]
    D -->|Read-Only K8s + PromQL| E[Evidence Sanitizer]
    E --> F[Bedrock Nova Lite RCA]
    F --> G[Deterministic Policy Gate]
    G --> H[DynamoDB Episode & Proposal]
    H --> I[Operator CLI: IAM + HMAC Gate]
    I -->|Approved| J[GitHub Pull Request]
    J --> K[Argo CD GitOps Sync]
```

---

## Live & Local URLs

> **Note**: The AWS demo environment (`*.demo.lovekumar.dev`) is currently decommissioned to eliminate cloud cost. Local URLs are defined in `devops/local/docker-compose.yml` and `devops/scripts/run-local-demo.sh`. Do not hardcode real passwords or secrets; configure `POSTGRES_PASSWORD` and `JWT_SECRET` via `.env`.

| Service | Historical AWS Host | Local URL | Port |
| :--- | :--- | :--- | :--- |
| **Boutique Frontend** (React + Vite) | `https://demo.lovekumar.dev` *(decommissioned)* | `http://localhost:3000` | `3000` |
| **API Gateway** (Node.js / Express) | `https://demo.lovekumar.dev/api` *(decommissioned)* | `http://localhost:3001` | `3001` |
| **Auth Service** (Node.js / Express) | ClusterIP only | `http://localhost:3002` | `3002` |
| **PostgreSQL 15** (`auth_db`) | ClusterIP StatefulSet | `localhost:5432` | `5432` |
| **AIOps Agent** (Python + LangGraph) | ClusterIP only | Internal `:8080` | `8080` |
| **Prometheus** | ClusterIP / port-forward | `http://localhost:9090` | `9090` |
| **Grafana** | `https://grafana.demo.lovekumar.dev` *(decommissioned)* | `http://localhost:3007` | `3007:3000` |
| **Argo CD** | `https://argocd.demo.lovekumar.dev` *(decommissioned)* | `kubectl port-forward` | `443` |

### Application Screenshots (Local 1440×900 Playwright Captures)

Captured locally against the React + Vite frontend (`http://localhost:3000`, without the backend API or Docker stack running).

| Storefront Home | Sign-In Page |
| :---: | :---: |
| ![Boutique Storefront Home (1440x900)](public/assets/storefront-home.png) | ![Boutique Sign-In Page (1440x900)](public/assets/storefront-login.png) |

---

## Core Engineering Pillars

| Layer | Technologies & Capabilities |
| :--- | :--- |
| **AIOps Reasoning Engine** | Python 3.11, LangGraph (8-node StateGraph), Pydantic v2 schemas, Amazon Bedrock Converse API (Nova Lite), deterministic offline simulation adapters |
| **Security & Approval Gate** | Read-only K8s RBAC, regex/key evidence sanitization, fail-closed policy allowlist (bounded memory/CPU patches only), AWS STS IAM caller verification, constant-time HMAC tokens, atomic compare-and-set (CAS) GitHub PRs |
| **GitOps & Infrastructure** | Terraform (modular VPC, EKS, KMS, ECR, SQS, DynamoDB, Secrets Manager), Kustomize base & production overlays, Argo CD auto-sync, Argo Rollouts canary strategy |
| **CI/CD & DevSecOps** | GitHub Actions pipeline with Terraform `fmt`, Ansible `--syntax-check`, Kustomize build validation, shell syntax checks, AIOps security regression suite, Trivy FS & container image scanning |
| **Observability & Backups** | Prometheus, Alertmanager, Grafana dashboards, Ansible PostgreSQL `pg_dump` runbook + scheduled Kubernetes CronJob to KMS-encrypted S3 |
| **Target Microservices** | React + Vite + TypeScript storefront, Node.js/Express API Gateway, Auth Service, PostgreSQL |

---

## Guardrails Built Into the AIOps Agent

1. **No Direct-to-Main Commits**: Passing `commit_to_main=True` raises `PermissionError` across all modes—every change must go through a reviewed Pull Request.
2. **Allowlisted Manifest Mutations**: Only specific workload manifests and bounded resource fields (`requests.memory`, `limits.memory`, etc.) can be patched.
3. **IAM & Operator Isolation**: Root principals, wildcard roles, and the AIOps worker's own IAM identity are explicitly blocked from approving remediations.
4. **Concurrency & Idempotence**: Concurrent approval attempts are serialized and protected with atomic state transitions so duplicate PRs are never opened.
5. **Secret-Free Persistence**: Approval tokens and raw credentials are stripped before RCA/proposal persistence in DynamoDB or local storage.

---

## Quick Start & Local Verification

You can run the full security regression suite and offline AIOps simulation locally with **zero AWS credentials or cloud cost**.

### 1. Run AIOps Unit & Security Regression Tests (27 Tests)

```bash
python -m unittest discover -s aiops/tests -p "test_*.py" -v
```

### 2. Run the Offline End-to-End AIOps Simulation

```bash
python -m venv .venv
# Windows: .\.venv\Scripts\Activate.ps1
# Linux/macOS: source .venv/bin/activate
pip install -r aiops/requirements-agent.txt

python aiops/demo_aiops_e2e.py
```

### 3. Explore the Operator Approval CLI (Simulation Mode)

```bash
python aiops/operator_cli.py list --simulate
python aiops/operator_cli.py show sim-prop-001 --simulate
```

### 4. Build the Microservices Locally

```bash
cd application
npm run install:all
npm run build
```

---

## Repository Structure

```text
sentinelops-platform/
├── aiops/                   # LangGraph agent, Bedrock client, policy engine, operator CLI & 27 security tests
├── application/             # React + Vite frontend, Node.js Gateway & Auth microservices
├── devops/
│   ├── terraform/           # Modular AWS infrastructure (VPC, EKS, KMS, ECR, SQS, DynamoDB)
│   ├── gitops/              # Kustomize base & production overlays, Argo CD & Argo Rollouts manifests
│   ├── ansible/             # PostgreSQL S3 backup playbook & local inventory
│   └── scripts/             # GitOps image digest updater
├── .github/workflows/       # GitHub Actions CI/CD & Trivy security scanning pipeline
├── proof/                   # Architecture diagrams, technical deep-dives & verification docs
└── scripts/                 # Operational helper scripts
```

---

## Additional Documentation

- [AIOps Agent Deep-Dive](aiops/README.md) — LangGraph workflow, sanitization, policy engine, and operator CLI
- [Terraform Infrastructure Guide](devops/terraform/README.md) — State management, persistent vs. environment roots
- [CI/CD Architecture](proof/ci-cd/ci-cd-architecture.md) — Validation gates, Trivy scanning, and OIDC deployment flow
- [Observability Stack](proof/monitoring/observability-stack.md) — Prometheus, Alertmanager, and Grafana setup
- [Security Architecture](proof/security/security-architecture.md) — IAM boundaries, KMS encryption, and approval controls

---

<div align="center">

**SentinelOps** — Engineered by [Love Kumar](https://github.com/myselflove)

</div>
