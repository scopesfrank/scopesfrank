🌐 [English](README.md) · [Deutsch](README.de.md)

### Frank Scotti - IT Systems Architect & Full-Stack Developer
**Trustworthy AI / AI Security**

**New to RAG security?** → [How do I make sure a local AI assistant only retrieves passages the respective user is allowed to read?](https://github.com/scopesfrank/local-rag-rbac)

15+ years in IT infrastructure and full-stack development, now focused on
secure, governance-compliant AI systems - and I show the evidence that they
actually run, not just descriptions of what they should do.

**Stack:** Python, PHP, JavaScript, C/C++, SQL/MySQL, Linux & Windows Server,
Git, Docker, n8n

#### What I focus on
- Chunk-level access control for retrieval (RBAC on a local RAG)
- Fail-closed gates in front of autonomous agent actions
- Transparency obligations under the EU AI Act (Art. 50) as versioned policy-as-code

#### Measured results

[![local-rag-rbac CI](https://github.com/scopesfrank/local-rag-rbac/actions/workflows/ci.yml/badge.svg)](https://github.com/scopesfrank/local-rag-rbac/actions/workflows/ci.yml) [![hermes-governance-framework CI](https://github.com/scopesfrank/hermes-governance-framework/actions/workflows/ci.yml/badge.svg)](https://github.com/scopesfrank/hermes-governance-framework/actions/workflows/ci.yml) [![devsecops-showcase CI](https://github.com/scopesfrank/devsecops-showcase/actions/workflows/security-scan.yml/badge.svg)](https://github.com/scopesfrank/devsecops-showcase/actions/workflows/security-scan.yml) [![ai-use-case-prioritizer CI](https://github.com/scopesfrank/ai-use-case-prioritizer/actions/workflows/ci.yml/badge.svg)](https://github.com/scopesfrank/ai-use-case-prioritizer/actions/workflows/ci.yml) [![ai-ops-governance CI](https://github.com/scopesfrank/ai-ops-governance/actions/workflows/ci.yml/badge.svg)](https://github.com/scopesfrank/ai-ops-governance/actions/workflows/ci.yml) [![teaming CI](https://github.com/scopesfrank/teaming/actions/workflows/ci.yml/badge.svg)](https://github.com/scopesfrank/teaming/actions/workflows/ci.yml) [![security-shorts CI](https://github.com/scopesfrank/security-shorts-production-pipeline/actions/workflows/docs-ci.yml/badge.svg)](https://github.com/scopesfrank/security-shorts-production-pipeline/actions/workflows/docs-ci.yml) [![ai-system-architecture CI](https://github.com/scopesfrank/ai-system-architecture/actions/workflows/docs-ci.yml/badge.svg)](https://github.com/scopesfrank/ai-system-architecture/actions/workflows/docs-ci.yml)

- **139 automated tests + 3 release gates in the public repos** (78 tests in the featured projects below, 61 more in [`teaming`](https://github.com/scopesfrank/teaming)), each documented with
  reproducible evidence (command, commit SHA, raw-log SHA-256): [`docs/TEST-EVIDENCE.md`](docs/TEST-EVIDENCE.md)
- Public CI on every repo (badges above) - the suites run in GitHub Actions, not only locally
- 567 tests in total, measured locally (the rest in non-public projects)
- An intentionally vulnerable app whose CI security gates **block the merge** on purpose

#### Featured projects

**Live proof of concept:** [`security-shorts-production-pipeline`](https://github.com/scopesfrank/security-shorts-production-pipeline) is the system running in production today - an automated production pipeline with two content segments, deterministic gates and a human release gate.

| Project | What it is |
|---|---|
| [**local-rag-rbac**](https://github.com/scopesfrank/local-rag-rbac) | Local RAG with **chunk-level RBAC**, a fail-closed hallucination gate and a measured test suite (injection, flooding, IAM). Runs fully on-prem - no cloud. |
| [**hermes-governance-framework**](https://github.com/scopesfrank/hermes-governance-framework) | Reference architecture for **governance gates around autonomous multi-agent workflows** - a fail-closed release-gate FSM (`BASELINE`/`OPEN`/`CLOSED`/`ERROR`) with a runnable, self-checking demo. |
| [**devsecops-showcase**](https://github.com/scopesfrank/devsecops-showcase) | An **intentionally vulnerable** app with a complete CI security pipeline (Semgrep, Trivy, Checkov, gitleaks) whose gates block the merge - deliberately red, on purpose. |
| [**ai-use-case-prioritizer**](https://github.com/scopesfrank/ai-use-case-prioritizer) | Prioritises AI use cases by **value × feasibility × EU AI Act risk**, with a 3-year ROI/TCO calculator and sensitivity analysis - a `prohibited` use case is a hard stop, however good the business case. |
| [**ai-ops-governance**](https://github.com/scopesfrank/ai-ops-governance) | **Governance-as-Code** for a local RAG: quality thresholds, an eval CI gate, an incident process and EU AI Act duties (Art. 11/12/14/72/73) are *enforced* by code and pipelines, not just documented. |
| [**ai-system-architecture**](https://github.com/scopesfrank/ai-system-architecture) | Production case study & ADR for **long-context autonomous agents**: prompt caching, empirical model routing and measured FinOps telemetry. |
| [**security-shorts-production-pipeline**](https://github.com/scopesfrank/security-shorts-production-pipeline) | **Production case study (live):** an **automated short-video production system** - two segments (2D comic / 3D-CGI), deterministic QA gates, a Chrome-CDP upload runner and a human release gate; EU-AI-Act disclosure. |

#### Also in production: AI operations & FinOps

![AI FinOps telemetry](./assets/ai-finops-kpis.png)

Measured production telemetry from a long-context autonomous agent workflow (~138K tokens/request): **+49.4% throughput at near-flat spend**, a **95.6% prompt-cache hit rate** cutting blended cost to **$0.02 / 1M tokens**, and **22 models** evaluated in production. Method, raw telemetry and stated limits: [ADR & case study](https://github.com/scopesfrank/ai-system-architecture/blob/main/docs/adr-ai-finops.md).

#### Certifications
Certified AI Manager (KI-Governance, EU AI Act, ROI) - Viona/IBB · Scrum & OKR · n8n Academy (all 4 certificates)

Each repo states its own limits honestly: what is *not* yet solved is documented next to what works.

🔗 [LinkedIn](https://linkedin.com/in/scotti-frank)

#### How these repositories are developed

These repositories were initially developed in an isolated local environment for security reasons. Each public repository starts with a sanitized snapshot; it does not contain the original private commit history. Future development is done incrementally in these repositories - with public CI, signed commits, and release tags. All secrets and environment-specific data were removed before publication.

**Evidence over claims:** what counts is what actually runs - public CI, tests, releases, and documented limits.
