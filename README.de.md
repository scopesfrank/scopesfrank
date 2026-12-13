🌐 [English](README.md) · [Deutsch](README.de.md)

### Frank Scotti | AI-Systemarchitekt
**AI-Security · Agenten-Governance · Local RAG · AI-FinOps**

**Neu bei RAG-Sicherheit?** → [Wie stelle ich sicher, dass ein lokaler KI-Assistent nur Textstellen abruft, die der jeweilige Nutzer lesen darf?](https://github.com/scopesfrank/local-rag-rbac)

Über 15 Jahre IT-Infrastruktur und Full-Stack-Entwicklung - das Fundament für
sichere, governance-konforme KI-Systeme. Ich zeige die Belege, dass sie
tatsächlich laufen, nicht nur Beschreibungen dessen, was sie tun sollten.

**Stack:** Python, PHP, JavaScript, C/C++, SQL/MySQL, Linux & Windows Server,
Git, Docker, n8n

#### Worauf ich fokussiere
- Zugriffskontrolle auf Chunk-Ebene für Retrieval (RBAC in einem lokalen RAG)
- Fail-closed-Gates vor autonomen Agenten-Aktionen
- Transparenzpflichten nach EU AI Act (Art. 50) als versionierte Policy-as-Code

#### Belegte Ergebnisse

[![local-rag-rbac CI](https://github.com/scopesfrank/local-rag-rbac/actions/workflows/ci.yml/badge.svg)](https://github.com/scopesfrank/local-rag-rbac/actions/workflows/ci.yml) [![hermes-governance-framework CI](https://github.com/scopesfrank/hermes-governance-framework/actions/workflows/ci.yml/badge.svg)](https://github.com/scopesfrank/hermes-governance-framework/actions/workflows/ci.yml) [![devsecops-showcase CI](https://github.com/scopesfrank/devsecops-showcase/actions/workflows/security-scan.yml/badge.svg)](https://github.com/scopesfrank/devsecops-showcase/actions/workflows/security-scan.yml) [![ai-use-case-prioritizer CI](https://github.com/scopesfrank/ai-use-case-prioritizer/actions/workflows/ci.yml/badge.svg)](https://github.com/scopesfrank/ai-use-case-prioritizer/actions/workflows/ci.yml) [![ai-ops-governance CI](https://github.com/scopesfrank/ai-ops-governance/actions/workflows/ci.yml/badge.svg)](https://github.com/scopesfrank/ai-ops-governance/actions/workflows/ci.yml) [![security-shorts CI](https://github.com/scopesfrank/security-shorts-production-pipeline/actions/workflows/docs-ci.yml/badge.svg)](https://github.com/scopesfrank/security-shorts-production-pipeline/actions/workflows/docs-ci.yml) [![ai-system-architecture CI](https://github.com/scopesfrank/ai-system-architecture/actions/workflows/docs-ci.yml/badge.svg)](https://github.com/scopesfrank/ai-system-architecture/actions/workflows/docs-ci.yml) [![agent-hq docs](https://github.com/scopesfrank/agent-hq/actions/workflows/docs-ci.yml/badge.svg)](https://github.com/scopesfrank/agent-hq/actions/workflows/docs-ci.yml)

- **139 automatisierte Tests + 3 Release-Gates in den öffentlichen Repos** - jeder mit reproduzierbarer
  Evidenz (Befehl, Commit-SHA, Roh-Log-SHA-256): [`docs/TEST-EVIDENCE.md`](docs/TEST-EVIDENCE.md)
- Eine bewusst verwundbare Anwendung mit dokumentierten Ausnahmen und **Merge-blockierenden Sicherheits-Gates für neue Findings**

#### Ausgewählte Projekte

**Live-Nachweis:** [`security-shorts-production-pipeline`](https://github.com/scopesfrank/security-shorts-production-pipeline) ist das System, das heute produktiv läuft - eine automatisierte Produktions-Pipeline mit zwei Sparten, deterministischen Gates und einem menschlichen Freigabe-Gate.

| Projekt | Worum es geht |
|---|---|
| [**local-rag-rbac**](https://github.com/scopesfrank/local-rag-rbac) | Lokales RAG mit **Chunk-Level-RBAC**, einem Fail-Closed-Halluzinations-Gate und einer gemessenen Testsuite (Injection, Flooding, IAM). Läuft vollständig on-prem - keine Cloud. |
| [**security-shorts-production-pipeline**](https://github.com/scopesfrank/security-shorts-production-pipeline) | **Produktiv-Fallstudie (live):** technisches **automatisiertes Kurzvideo-Produktionssystem** - zwei Sparten (2D-Comic / 3D-CGI), deterministische QA-Gates, ein YouTube-Data-API-v3-Upload-Runner und ein menschliches Freigabe-Gate; EU-AI-Act-Transparenz. |
| [**ai-system-architecture**](https://github.com/scopesfrank/ai-system-architecture) | Produktiv-Case-Study & ADR für **Long-Context-KI-Agenten**: Prompt Caching, empirisches Model Routing und gemessene FinOps-Telemetrie. |
| [**agent-hq**](https://github.com/scopesfrank/agent-hq) | Ein **interaktives 3D-Operations-Center** für eine laufende Multi-Agenten-Flotte: Agentenstatus, Aufgaben-Board und geplante Jobs live in einem begehbaren Browser-Büro - eine **räumliche Konsole für menschliche Aufsicht**. |

#### Weitere Fallstudien

| Projekt | Worum es geht |
|---|---|
| [**hermes-governance-framework**](https://github.com/scopesfrank/hermes-governance-framework) | Referenzarchitektur für **Governance-Gates um autonome Multi-Agenten-Workflows** - eine fail-closed Release-Gate-FSM (`BASELINE`/`OPEN`/`CLOSED`/`ERROR`) mit lauffähiger, selbstprüfender Demo. |
| [**devsecops-showcase**](https://github.com/scopesfrank/devsecops-showcase) | Eine **bewusst verwundbare Anwendung mit dokumentierten Ausnahmen und Merge-blockierenden Sicherheits-Gates für neue Findings**; die Pipeline (Semgrep, Trivy, Checkov, gitleaks) greift weiterhin bei jedem neuen Finding. |
| [**ai-use-case-prioritizer**](https://github.com/scopesfrank/ai-use-case-prioritizer) | Priorisiert KI-Use-Cases nach **Wert × Machbarkeit × EU-AI-Act-Risiko**, mit 3-Jahres-ROI-/TCO-Rechner und Sensitivitätsanalyse - ein verbotener (`prohibited`) Use Case ist ein Hard Stop, egal wie gut der Business Case ist. |
| [**ai-ops-governance**](https://github.com/scopesfrank/ai-ops-governance) | **Governance-as-Code** für ein lokales RAG: Qualitätsschwellen, Eval-CI-Gate, Incident-Prozess und EU-AI-Act-Pflichten (Art. 11/12/14/72/73) werden per Code und Pipeline **durchgesetzt**, nicht nur dokumentiert. |

#### Auch produktiv: AI-Betrieb & FinOps

![AI-FinOps-Telemetrie](./assets/ai-finops-kpis.png)

Gemessene Produktions-Telemetrie (**30-Tage-Fenster bis 10.12.2026**, Anbieter-Nutzungs-Dashboard) aus einem Long-Context-Agent-Workflow (~138K Tokens/Request): **+49,4 % Tokenvolumen bei +3,1 % Gesamtkosten**, **95,6 % Prompt-Cache-Trefferquote** (Blended-Kosten auf **$0,02 / 1M Tokens**) und **22 Modelle** über produktive und experimentelle Workloads hinweg. Methodik, Roh-Telemetrie und benannte Grenzen: [ADR & Case Study](https://github.com/scopesfrank/ai-system-architecture/blob/main/docs/adr-ai-finops.md).

#### Weitere Projekte

Neben- und Lernprojekte - öffentlich, außerhalb des AI-Security-Fokus:

- [**teaming**](https://github.com/scopesfrank/teaming) - ein kleines Kollaborations-/Team-Koordinationstool.
- *(mehr folgt: Arduino- und C/C++-Projekte.)*

#### Zertifizierungen
Zertifizierter KI-Manager (KI-Governance, EU AI Act, ROI) - Viona/IBB · Scrum & OKR · n8n Academy (alle 4 Zertifikate)

Jedes Repo benennt seine eigenen Grenzen ehrlich: was noch *nicht* gelöst ist, steht neben dem, was funktioniert.

🔗 [LinkedIn](https://linkedin.com/in/scotti-frank)

#### Wie diese Repositories entwickelt werden

Diese Repositories wurden aus Sicherheitsgründen zunächst in einer isolierten lokalen Umgebung entwickelt. Jedes öffentliche Repository startet mit einem bereinigten Snapshot; es enthält nicht die ursprüngliche private Commit-Historie. Die Weiterentwicklung erfolgt inkrementell in diesen Repositories - mit öffentlicher CI und Release-Tags. Alle Secrets und umgebungsspezifischen Daten wurden vor der Veröffentlichung entfernt.

**Belege statt Behauptungen:** Entscheidend ist, was tatsächlich läuft - öffentliche CI, Tests, Releases und dokumentierte Grenzen.
