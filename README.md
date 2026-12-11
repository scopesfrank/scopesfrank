🌐 [English](README.md) · [Deutsch](README.de.md)

### Frank Scotti - IT-Systemarchitekt & Full-Stack Developer
**Trustworthy AI / AI Security**

[![local-rag-rbac CI](https://github.com/scopesfrank/local-rag-rbac/actions/workflows/ci.yml/badge.svg)](https://github.com/scopesfrank/local-rag-rbac/actions/workflows/ci.yml) [![hermes-governance-framework CI](https://github.com/scopesfrank/hermes-governance-framework/actions/workflows/ci.yml/badge.svg)](https://github.com/scopesfrank/hermes-governance-framework/actions/workflows/ci.yml) [![devsecops-showcase CI](https://github.com/scopesfrank/devsecops-showcase/actions/workflows/security-scan.yml/badge.svg)](https://github.com/scopesfrank/devsecops-showcase/actions/workflows/security-scan.yml) [![ai-use-case-prioritizer CI](https://github.com/scopesfrank/ai-use-case-prioritizer/actions/workflows/ci.yml/badge.svg)](https://github.com/scopesfrank/ai-use-case-prioritizer/actions/workflows/ci.yml) [![ai-ops-governance CI](https://github.com/scopesfrank/ai-ops-governance/actions/workflows/ci.yml/badge.svg)](https://github.com/scopesfrank/ai-ops-governance/actions/workflows/ci.yml) [![teaming CI](https://github.com/scopesfrank/teaming/actions/workflows/ci.yml/badge.svg)](https://github.com/scopesfrank/teaming/actions/workflows/ci.yml) [![security-shorts CI](https://github.com/scopesfrank/security-shorts-production-pipeline/actions/workflows/docs-ci.yml/badge.svg)](https://github.com/scopesfrank/security-shorts-production-pipeline/actions/workflows/docs-ci.yml) [![ai-system-architecture CI](https://github.com/scopesfrank/ai-system-architecture/actions/workflows/docs-ci.yml/badge.svg)](https://github.com/scopesfrank/ai-system-architecture/actions/workflows/docs-ci.yml)

15+ years in IT infrastructure and full-stack development, now focused on
secure, governance-compliant AI systems - and I show the evidence that they
actually run, not just descriptions of what they should do.

**New to RAG security?** → [How do I make sure a local AI assistant only retrieves passages the respective user is allowed to read?](https://github.com/scopesfrank/local-rag-rbac)

**Stack:** Python, PHP, JavaScript, C/C++, SQL/MySQL, Linux & Windows Server,
Git, Docker, n8n

#### What I focus on
- Chunk-level access control for retrieval (RBAC on a local RAG)
- Fail-closed gates in front of autonomous agent actions
- Transparency obligations under the EU AI Act (Art. 50) as versioned policy-as-code

#### Measured results
- **139 automated tests + 3 release gates in the public repos** (78 tests in the featured projects below, 61 more in [`teaming`](https://github.com/scopesfrank/teaming)), each documented with
  reproducible evidence (command, commit SHA, raw-log SHA-256): [`docs/TEST-EVIDENCE.md`](docs/TEST-EVIDENCE.md)
- Public CI on every repo (badges above) - the suites run in GitHub Actions, not only locally
- 567 tests in total, measured locally (the rest in non-public projects)
- An intentionally vulnerable app whose CI security gates **block the merge** on purpose

#### Featured projects

| Project | What it is |
|---|---|
| [**local-rag-rbac**](https://github.com/scopesfrank/local-rag-rbac) | Local RAG with **chunk-level RBAC**, a fail-closed hallucination gate and a measured test suite (injection, flooding, IAM). Runs fully on-prem - no cloud. |
| [**hermes-governance-framework**](https://github.com/scopesfrank/hermes-governance-framework) | Reference architecture for **governance gates around autonomous multi-agent workflows** - a fail-closed release-gate FSM (`BASELINE`/`OPEN`/`CLOSED`/`ERROR`) with a runnable, self-checking demo. |
| [**devsecops-showcase**](https://github.com/scopesfrank/devsecops-showcase) | An **intentionally vulnerable** app with a complete CI security pipeline (Semgrep, Trivy, Checkov, gitleaks) whose gates block the merge - deliberately red, on purpose. |
| [**ai-use-case-prioritizer**](https://github.com/scopesfrank/ai-use-case-prioritizer) | Prioritises AI use cases by **value × feasibility × EU AI Act risk**, with a 3-year ROI/TCO calculator and sensitivity analysis - a `prohibited` use case is a hard stop, however good the business case. |
| [**ai-ops-governance**](https://github.com/scopesfrank/ai-ops-governance) | **Governance-as-Code** for a local RAG: quality thresholds, an eval CI gate, an incident process and EU AI Act duties (Art. 11/12/14/72/73) are *enforced* by code and pipelines, not just documented. |
| [**security-shorts-production-pipeline**](https://github.com/scopesfrank/security-shorts-production-pipeline) | Technical case study of an **automated short-video production system** - two segments (2D comic / 3D-CGI), deterministic QA gates, a Chrome-CDP upload runner and a human release gate; EU-AI-Act disclosure. |
| [**ai-system-architecture**](https://github.com/scopesfrank/ai-system-architecture) | Production case study & ADR for **long-context autonomous agents**: prompt caching, empirical model routing and measured FinOps telemetry. |

#### AI System Architecture & FinOps in Practice

![AI FinOps Telemetry](./assets/ai-finops-kpis.png)

Real-world 30-day telemetry from running a long-context autonomous agent workflow (~138K avg. tokens/request):

- **Volume vs. Cost Decoupling:** Scaled token throughput by **+49.4%** (4.34B tokens / 31.4K requests) while keeping total spend nearly flat at **$76.79** (+3.1%).
- **Deterministic Prompt Caching:** Maintained a **95.6% cache hit rate**, driving blended unit costs down by **31.0%** to **$0.02 / 1M tokens**.
- **Empirical Model Selection:** Evaluated **22 models** in production; a cost-efficient model aligned with the agent harness outperformed a significantly more expensive frontier model in both reliability and problem-solving quality.

*Context for the numbers:* the **$0.02 / 1M tokens** is a *blended* rate over cached and uncached tokens - 95.6% of prompt tokens hit the prefix cache (billed at a fraction of the input price) and the primary model is a cost-efficient one, not a frontier tier. The "frontier model" comparison rests on **observed reliability and problem-solving behaviour in the same harness**, not a public benchmark - method, raw telemetry and stated limits: [see the ADR](https://github.com/scopesfrank/ai-system-architecture/blob/main/docs/adr-ai-finops.md).

→ *Full architectural breakdown & trade-offs: [AI System Architecture (AI Focus)](https://github.com/scopesfrank/ai-system-architecture)*

<details>
<summary>🇩🇪 Deutsche Version</summary>

Reale 30-Tage-Telemetrie aus einem produktiven Long-Context-Agent-Workflow (~138K Tokens/Request im Schnitt):

- **Entkopplung von Volumen & Kosten:** Durchsatz um **+49,4 %** gesteigert (4,34 Mrd. Tokens / 31,4K Requests) bei nahezu stabilen Gesamtkosten von **$76,79** (+3,1 %).
- **Deterministisches Prompt Caching:** Stabile **95,6 % Cache Hit Rate**, wodurch die Blended-Stückkosten um **31,0 %** auf **$0,02 / 1M Tokens** gesunken sind.
- **Empirische Modellauswahl:** **22 Modelle** im produktiven Einsatz evaluiert - ein günstiges, sauber auf den Agent-Harness abgestimmtes Modell übertraf ein deutlich teureres Frontier-Modell sowohl bei der Zuverlässigkeit als auch bei der Lösungsqualität.

→ *Vollständige Architektur-Analyse & Trade-offs: [IT-Systemarchitektur-Repository](https://github.com/scopesfrank/ai-system-architecture)*

</details>

#### Certifications
Certified AI Manager (KI-Governance, EU AI Act, ROI) - Viona/IBB · Scrum & OKR · n8n Academy (all 4 certificates)

Each repo states its own limits honestly: what is *not* yet solved is documented next to what works.

🔗 [LinkedIn](https://linkedin.com/in/scotti-frank)

#### How these repositories are developed

These repositories were initially developed in an isolated local environment for security reasons. Each public repository starts with a sanitized snapshot; it does not contain the original private commit history. Future development is done incrementally in these repositories - with public CI, signed commits, and release tags. All secrets and environment-specific data were removed before publication.

**Evidence over claims:** what counts is what actually runs - public CI, tests, releases, and documented limits.
