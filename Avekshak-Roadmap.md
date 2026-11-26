# 🛡️ Avekshak Roadmap

> Open-source, self-hosted AI Security Operations Center — built to cut through alert noise and surface what actually matters.

---

## 📍 Current Release — v0.3.0

| | |
|---|---|
| **Pipeline** | Wazuh → Detection → Correlation → LLM Triage → Dashboard |
| **Detection rules** | 11 rules: auth failures, brute-force, AWS access, file integrity, impossible travel |
| **AI model** | Runs locally via Ollama — no data leaves your machine |
| **Human-in-the-loop** | AI investigates, human decides. Nothing acts without approval |
| **CI/CD** | Test enforcement, semantic releases, OpenSSF Scorecard, SonarCloud |

---

## 🚀 Up Next — v0.4.0

> All of these are open issues and ready to work on. Great starting points for new contributors.

| Issue | What | Label |
|-------|------|-------|
| [#23](https://github.com/avekshak/avekshak/issues/23) | Add privilege-escalation, port-scan & off-hours-login detection rules | `good first issue` |
| [#24](https://github.com/avekshak/avekshak/issues/24) | Replace hardcoded known-bad IP list with a configurable feed | `good first issue` |
| [#25](https://github.com/avekshak/avekshak/issues/25) | Add `regex` operator to the rule evaluator | `good first issue` |
| [#26](https://github.com/avekshak/avekshak/issues/26) | Wire up the polling loop in the Wazuh connector | `good first issue` |
| [#29](https://github.com/avekshak/avekshak/issues/29) | Incident detail page | `good first issue` |
| [#30](https://github.com/avekshak/avekshak/issues/30) | Live refresh — auto-update incident list | `good first issue` |

---

## 🗺️ Medium-term — v1.0.0

**Connectors & Ingest**
- AWS SQS connector — pull CloudTrail and GuardDuty events via SQS ([#27](https://github.com/avekshak/avekshak/issues/27))
- Threat intel integration — replace static IP blocklist with live feeds (AbuseIPDB, OTX)

**Correlation & Detection**
- Secondary correlation key — group alerts by `target.host` in addition to `actor.ip` ([#28](https://github.com/avekshak/avekshak/issues/28))
- Alert suppression — define suppression windows in rules to reduce noise
- More rule operators — `regex`, `cidr`, `rate`

**AI & Triage**
- Multi-model support — let users choose their local model beyond `llama3.2:3b`
- Structured evidence output — machine-readable investigation ledger format

**Frontend**
- Incident timeline view — visualise the sequence of events that formed an incident
- Analyst notes — attach human context to an incident before approving or dismissing

---

## 🌐 Longer-term Ideas

| Idea | What it unlocks |
|------|----------------|
| More connectors | Cloudflare, GCP, Azure, Okta, CrowdStrike |
| Notifications | Push critical incidents to Slack or email |
| One-click deploy | Helm chart for Kubernetes, Railway/Render template |
| Detection rule marketplace | Community-contributed rule packs |
| RBAC | Multi-user support with role-based access |

---

## 🤝 Contributing

We actively welcome contributions — this project is built to grow with the community.

- Browse [`good first issue`](https://github.com/avekshak/avekshak/labels/good%20first%20issue) for a scoped, well-defined starting point
- Read [CONTRIBUTING.md](../blob/main/CONTRIBUTING.md) before opening a PR
- Open a [Discussion](https://github.com/avekshak/avekshak/discussions) to propose something new before building it

---

*Current version: **v0.3.0** · [Changelog](../blob/main/CHANGELOG.md) · [MIT License](../blob/main/LICENSE)*
