# 👋 Hi, I'm Juan Carlos (Juanka)

**AI Platform Engineer** · 10+ years building platforms, infrastructure, services, apps and developer tooling (Mercado Libre, Bitso, Compass).

I build platforms where **people and AI agents build, deploy and operate software through the same path**: humans set the intent and keep control, agents do the work. I care about guardrails, evals and observability.

📍 Buenos Aires, Argentina · 🌎 Remote · 📫 juanki.ijcog@gmail.com · 💼 [LinkedIn](https://www.linkedin.com/in/juank-dev/)

---

## 🚀 Projects

### 🛸 [Kruzer](https://github.com/devjuank/kruzer) — AI software factory
A self-hosted platform where agents get tasks from Slack, work in isolated Kubernetes sandboxes, and come back with pull requests, on the same platform developers use.

- **GitOps from zero:** RKE2 (local) → EKS (prod) behind an infra/platform contract; Argo CD app-of-apps
- **AI gateway:** LiteLLM as the only way to reach models (budgets per agent, provider-agnostic)
- **Platform as tools:** Backstage catalog and templates exposed to agents through MCP
- **Agent isolation:** hardened ephemeral pods, deny-by-default egress (Cilium FQDN policies), short-lived tokens
- **Status:** Phase 0 done. `make up` builds the whole platform from scratch in ~9 min with 55 automated checks · Phase 1 (Backstage + MCP) in progress

`Kubernetes` `Argo CD` `Cilium` `Backstage` `LiteLLM` `MCP` `OpenBao` `External Secrets` `Claude Code`

### 🔍 [AI PR Quality Gate](https://github.com/devjuank/student-progress) — agent code reviewer
Reviews every pull request against team standards and decides **block / review / comment / approve**.

- Deterministic checks (secrets, PII in logs, tests, lint) plus an LLM review through LiteLLM
- **Evals:** golden set of PRs with ground truth → precision, recall, decision accuracy, cost and latency
- **Secure by design:** the reviewer runs from the base branch and never executes PR code

`Python` `LiteLLM` `Claude` `GitHub Actions` `Evals`

---

## 🏆 Highlights

- Built a **platform-support AI agent at Bitso** that resolves **~20% of engineer tickets on its own** and pre-investigates the rest
- Integrated **MCP servers** (Argo CD, Datadog, GitHub, Splunk, Slack, Jira), an **LLM proxy (LiteLLM)** and **knowledge RAG** for engineering teams
- SRE at **Mercado Libre**, running platforms at large scale

---

## 🛠️ Stack

- **AI Platform:** LiteLLM, MCP, Claude Code / Agent SDK, RAG, LLM evals, OpenTelemetry
- **Cloud & Kubernetes:** AWS (EKS, ECS, Lambda, IAM…), GCP, Kubernetes, Argo CD, Helm
- **IaC & CI/CD:** Terraform, GitHub Actions, GitLab CI, CircleCI
- **Observability:** Prometheus, Grafana, Datadog, ELK / OpenSearch
- **Languages:** Go, Python, Bash

---

## 🤝 Open to

AI Platform / Platform Engineering roles and collaborations on agent infrastructure, developer platforms and AI-powered operations.
