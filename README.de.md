🌐 [English](README.md) · [Deutsch](README.de.md)

### Frank Scotti - IT-Systemarchitekt & Full-Stack Developer
**Trustworthy AI / AI Security**

[![local-rag-rbac CI](https://github.com/scopesfrank/local-rag-rbac/actions/workflows/ci.yml/badge.svg)](https://github.com/scopesfrank/local-rag-rbac/actions/workflows/ci.yml) [![hermes-governance-framework CI](https://github.com/scopesfrank/hermes-governance-framework/actions/workflows/ci.yml/badge.svg)](https://github.com/scopesfrank/hermes-governance-framework/actions/workflows/ci.yml) [![devsecops-showcase CI](https://github.com/scopesfrank/devsecops-showcase/actions/workflows/security-scan.yml/badge.svg)](https://github.com/scopesfrank/devsecops-showcase/actions/workflows/security-scan.yml) [![ai-use-case-prioritizer CI](https://github.com/scopesfrank/ai-use-case-prioritizer/actions/workflows/ci.yml/badge.svg)](https://github.com/scopesfrank/ai-use-case-prioritizer/actions/workflows/ci.yml) [![ai-ops-governance CI](https://github.com/scopesfrank/ai-ops-governance/actions/workflows/ci.yml/badge.svg)](https://github.com/scopesfrank/ai-ops-governance/actions/workflows/ci.yml) [![teaming CI](https://github.com/scopesfrank/teaming/actions/workflows/ci.yml/badge.svg)](https://github.com/scopesfrank/teaming/actions/workflows/ci.yml) [![security-shorts CI](https://github.com/scopesfrank/security-shorts-production-pipeline/actions/workflows/docs-ci.yml/badge.svg)](https://github.com/scopesfrank/security-shorts-production-pipeline/actions/workflows/docs-ci.yml) [![ai-system-architecture CI](https://github.com/scopesfrank/ai-system-architecture/actions/workflows/docs-ci.yml/badge.svg)](https://github.com/scopesfrank/ai-system-architecture/actions/workflows/docs-ci.yml)

Über 15 Jahre IT-Infrastruktur und Full-Stack-Entwicklung, heute fokussiert auf
sichere, governance-konforme KI-Systeme - und ich zeige die Belege, dass sie
tatsächlich laufen, nicht nur Beschreibungen dessen, was sie tun sollten.

**Neu bei RAG-Sicherheit?** → [Wie stelle ich sicher, dass ein lokaler KI-Assistent nur Textstellen abruft, die der jeweilige Nutzer lesen darf?](https://github.com/scopesfrank/local-rag-rbac)

**Stack:** Python, PHP, JavaScript, C/C++, SQL/MySQL, Linux & Windows Server,
Git, Docker, n8n

#### Worauf ich fokussiere
- Zugriffskontrolle auf Chunk-Ebene für Retrieval (RBAC in einem lokalen RAG)
- Fail-closed-Gates vor autonomen Agenten-Aktionen
- Transparenzpflichten nach EU AI Act (Art. 50) als versionierte Policy-as-Code

#### Belegte Ergebnisse
- **139 automatisierte Tests + 3 Release-Gates in den öffentlichen Repos** (78 Tests in den unten gelisteten Featured-Projekten, 61 weitere in [`teaming`](https://github.com/scopesfrank/teaming)), jeder mit
  reproduzierbarer Evidenz (Befehl, Commit-SHA, Roh-Log-SHA-256): [`docs/TEST-EVIDENCE.md`](docs/TEST-EVIDENCE.md)
- Öffentliche CI in jedem Repo (Badges oben) - die Suiten laufen in GitHub Actions, nicht nur lokal
- 567 Tests insgesamt, lokal gemessen (der Rest in nicht-öffentlichen Projekten)
- Eine absichtlich verwundbare App, deren CI-Sicherheits-Gates den **Merge blockieren**

#### Ausgewählte Projekte

| Projekt | Worum es geht |
|---|---|
| [**local-rag-rbac**](https://github.com/scopesfrank/local-rag-rbac) | Lokales RAG mit **Chunk-Level-RBAC**, einem Fail-Closed-Halluzinations-Gate und einer gemessenen Testsuite (Injection, Flooding, IAM). Läuft vollständig on-prem - keine Cloud. |
| [**hermes-governance-framework**](https://github.com/scopesfrank/hermes-governance-framework) | Referenzarchitektur für **Governance-Gates um autonome Multi-Agenten-Workflows** - eine fail-closed Release-Gate-FSM (`BASELINE`/`OPEN`/`CLOSED`/`ERROR`) mit lauffähiger, selbstprüfender Demo. |
| [**devsecops-showcase**](https://github.com/scopesfrank/devsecops-showcase) | Eine **absichtlich verwundbare** App mit vollständiger CI-Sicherheitspipeline (Semgrep, Trivy, Checkov, gitleaks), deren Gates den Merge blockieren - bewusst rot, mit Absicht. |
| [**ai-use-case-prioritizer**](https://github.com/scopesfrank/ai-use-case-prioritizer) | Priorisiert KI-Use-Cases nach **Wert × Machbarkeit × EU-AI-Act-Risiko**, mit 3-Jahres-ROI-/TCO-Rechner und Sensitivitätsanalyse - ein verbotener (`prohibited`) Use Case ist ein Hard Stop, egal wie gut der Business Case ist. |
| [**ai-ops-governance**](https://github.com/scopesfrank/ai-ops-governance) | **Governance-as-Code** für ein lokales RAG: Qualitätsschwellen, Eval-CI-Gate, Incident-Prozess und EU-AI-Act-Pflichten (Art. 11/12/14/72/73) werden per Code und Pipeline **durchgesetzt**, nicht nur dokumentiert. |
| [**ai-system-architecture**](https://github.com/scopesfrank/ai-system-architecture) | Produktiv-Case-Study & ADR für **Long-Context-KI-Agenten**: Prompt Caching, empirisches Model Routing und gemessene FinOps-Telemetrie. |
| [**security-shorts-production-pipeline**](https://github.com/scopesfrank/security-shorts-production-pipeline) | Technische Fallstudie eines **automatisierten Kurzvideo-Produktionssystems** - zwei Sparten (2D-Comic / 3D-CGI), deterministische QA-Gates, ein Chrome-CDP-Upload-Runner und ein menschliches Freigabe-Gate; EU-AI-Act-Transparenz. |

#### KI-Systemarchitektur & FinOps in der Praxis

![AI-FinOps-Telemetrie](./assets/ai-finops-kpis.png)

Reale 30-Tage-Telemetrie aus einem produktiven Long-Context-Agent-Workflow (~138K Tokens/Request im Schnitt):

- **Entkopplung von Volumen & Kosten:** Durchsatz um **+49,4 %** gesteigert (4,34 Mrd. Tokens / 31,4K Requests) bei nahezu stabilen Gesamtkosten von **$76,79** (+3,1 %).
- **Deterministisches Prompt Caching:** Stabile **95,6 % Cache Hit Rate**, wodurch die Blended-Stückkosten um **31,0 %** auf **$0,02 / 1M Tokens** gesunken sind.
- **Empirische Modellauswahl:** **22 Modelle** im produktiven Einsatz evaluiert - ein günstiges, sauber auf den Agent-Harness abgestimmtes Modell übertraf ein deutlich teureres Frontier-Modell sowohl bei der Zuverlässigkeit als auch bei der Lösungsqualität.

*Kontext zu den Zahlen:* Die **$0,02 / 1M Tokens** sind ein *Blended*-Wert über gecachte und ungecachte Tokens - 95,6 % der Prompt-Tokens trafen den Prefix-Cache (zu einem Bruchteil des Input-Preises) und das Hauptmodell ist ein kosteneffizientes, kein Frontier-Modell. Der „Frontier-Modell"-Vergleich beruht auf **beobachteter Zuverlässigkeit und Problemlöseverhalten im selben Harness**, nicht auf einem öffentlichen Benchmark - Methodik, Roh-Telemetrie und benannte Grenzen: [siehe ADR](https://github.com/scopesfrank/ai-system-architecture/blob/main/docs/adr-ai-finops.md).

→ *Vollständige Architektur-Analyse & Trade-offs: [KI-Systemarchitektur (AI-Fokus)](https://github.com/scopesfrank/ai-system-architecture)*

#### Zertifizierungen
Zertifizierter KI-Manager (KI-Governance, EU AI Act, ROI) - Viona/IBB · Scrum & OKR · n8n Academy (alle 4 Zertifikate)

Jedes Repo benennt seine eigenen Grenzen ehrlich: was noch *nicht* gelöst ist, steht neben dem, was funktioniert.

🔗 [LinkedIn](https://linkedin.com/in/scotti-frank)

#### Wie diese Repositories entwickelt werden

Diese Repositories wurden aus Sicherheitsgründen zunächst in einer isolierten lokalen Umgebung entwickelt. Jedes öffentliche Repository startet mit einem bereinigten Snapshot; es enthält nicht die ursprüngliche private Commit-Historie. Die Weiterentwicklung erfolgt inkrementell in diesen Repositories - mit öffentlicher CI, signierten Commits und Release-Tags. Alle Secrets und umgebungsspezifischen Daten wurden vor der Veröffentlichung entfernt.

**Belege statt Behauptungen:** Entscheidend ist, was tatsächlich läuft - öffentliche CI, Tests, Releases und dokumentierte Grenzen.
