# 2026–2027 Technical Certification Blueprint & Change Checklists

Open-source, printable GitHub-flavored Markdown (`- [ ]`) objective checklists and syllabus-change trackers for four newly launched or majorly revised late-2026 & Q1-2027 IT, cloud, security, and agentic AI certifications:

- **CompTIA Security+ (`SY0-801` v8)** — Launched Nov 17, 2026 (`SY0-701` retires June 2027)
- **AWS Certified Machine Learning Engineer – Associate (`MLA-C02`)** — GA Jan 14, 2027 (replaces `MLA-C01`)
- **GitHub Certified: Agentic AI Developer (`GH-600`)** — Late-2026 launch (Pearson VUE / Microsoft Learn)
- **Microsoft Certified: AI Agent Builder Associate (`AB-620`)** — Major Study Guide Update Dec 18, 2026

All checklists are 100% original study trackers synthesized strictly from publicly published exam objectives — zero leaked questions, zero brain dumps.

---

## Quick Comparison: 2026–2027 Exam Blueprints

| Exam Code | Certification Name | Launch / Update Window | Official Fee (USD) | Passing Score | Length & Format | Checklist | Free 10-Q Weighted Diagnostic |
| :--- | :--- | :--- | :---: | :---: | :--- | :--- | :--- |
| **`SY0-801`** | CompTIA Security+ (v8) | Launched **Nov 17, 2026** (`SY0-701` retires June 2027) | **`$400`** | **`750 / 900`** | Max 90 Q (MCQ + PBQ) · 90 min | [sy0-801-vs-sy0-701.md](checklists/sy0-801-vs-sy0-701.md) | [Take SY0-801 Diagnostic](https://nextgencertprep.com/sy0-801/diagnostic/) |
| **`MLA-C02`** | AWS Certified Machine Learning Engineer – Associate | **GA Jan 14, 2027** (replaces `MLA-C01`) | **`$150`** | **`720 / 1000`** | 65 Q (50 scored + 15 unscored) · 130 min | [aws-mla-c02-blueprint.md](checklists/aws-mla-c02-blueprint.md) | [Take MLA-C02 Diagnostic](https://nextgencertprep.com/mla-c02/diagnostic/) |
| **`GH-600`** | GitHub Certified: Agentic AI Developer | **Late-2026 Launch** (Pearson VUE / MS Learn) | **`$165`** | **`700 / 1000`** | 60 Q (scenario MCQ) · 120 min | [github-gh-600-blueprint.md](checklists/github-gh-600-blueprint.md) | [Take GH-600 Diagnostic](https://nextgencertprep.com/gh-600/diagnostic/) |
| **`AB-620`** | Microsoft Certified: AI Agent Builder Associate | **Dec 18, 2026** Major Study Guide Update | **`$165`** | **`700 / 1000`** | 60 Q (case-study & Copilot Studio) · 120 min | [microsoft-ab-620-blueprint.md](checklists/microsoft-ab-620-blueprint.md) | [Take AB-620 Diagnostic](https://nextgencertprep.com/ab-620/diagnostic/) |

---

## Domain Weight Summary Tables

### 1. CompTIA Security+ (`SY0-801` v8) — 5 Domains

| Domain | Title | `SY0-701` | `SY0-801` | Delta |
| :--- | :--- | :---: | :---: | :---: |
| `1.0` | General Security Concepts | 12% | **16%** | `+4%` |
| `2.0` | Threats, Vulnerabilities, and Attacks | 22% | **24%** | `+2%` |
| `3.0` | Security Architecture | 18% | **19%** | `+1%` |
| `4.0` | Security Operations | 28% | **27%** | `-1%` |
| `5.0` | Security Program Management and Oversight | 20% | **14%** | `-6%` |

> Full checklist & deltas: [checklists/sy0-801-vs-sy0-701.md](checklists/sy0-801-vs-sy0-701.md)

### 2. AWS Machine Learning Engineer – Associate (`MLA-C02`) — 4 Domains

| Domain | Title | `MLA-C01` | `MLA-C02` | Delta |
| :--- | :--- | :---: | :---: | :---: |
| `Domain 1` | Data Preparation for ML and AI | 28% | **28%** | `0%` (adds RAG chunking & vector prep) |
| `Domain 2` | ML Model and Foundation Model (FM) Development | 26% | **24%** | `-2%` (adds FM customization & distillation) |
| `Domain 3` | Deployment and Orchestration of ML and AI Workflows | 22% | **24%** | `+2%` (adds Inference Components & Bedrock Agents) |
| `Domain 4` | Operating, Monitoring, and Securing ML and AI Solutions | 24% | **24%** | `0%` (adds Bedrock Guardrails & LLMOps) |

> Full checklist & deltas: [checklists/aws-mla-c02-blueprint.md](checklists/aws-mla-c02-blueprint.md)

### 3. GitHub Certified: Agentic AI Developer (`GH-600`) — 6 Domains

| Domain | Title | Weight |
| :--- | :--- | :---: |
| `Domain 1` | Prepare Agent Architecture & SDLC Processes | **18%** |
| `Domain 2` | Implement Tool Use & Environment Interaction / MCP | **22%** |
| `Domain 3` | Manage Memory, State & Execution | **12%** |
| `Domain 4` | Perform Evaluation, Error Analysis & Tuning | **18%** |
| `Domain 5` | Orchestrate Multi-Agent Coordination | **18%** |
| `Domain 6` | Implement Guardrails & Accountability | **12%** |

> Full checklist & GH-300 comparison: [checklists/github-gh-600-blueprint.md](checklists/github-gh-600-blueprint.md)

### 4. Microsoft Certified: AI Agent Builder Associate (`AB-620`) — 3 Domains

| Domain | Title | Weight (Dec 18, 2026 Update) |
| :--- | :--- | :---: |
| `Domain 1` | Plan & Configure Agent Solutions | **33%** |
| `Domain 2` | Integrate & Extend Agents in Copilot Studio | **44%** |
| `Domain 3` | Test, Secure & Manage Agents | **23%** |

> Full checklist & Dec 18 update summary: [checklists/microsoft-ab-620-blueprint.md](checklists/microsoft-ab-620-blueprint.md)

---

## How to Use These Checklists

1. **Fork this repository** (or copy a single checklist into a private GitHub Issue, Notion page, or Obsidian vault) so you can toggle `- [ ]` boxes as you master each objective.
2. **Study in descending domain-weight order**:
   - `SY0-801`: Start with Domain 4 (27%) + Domain 2 (24%) = **51%** of the exam.
   - `MLA-C02`: Start with Domain 1 (28%) + GenAI/Bedrock integration across Domains 2–4.
   - `GH-600`: Start with Domain 2 MCP/Tools (22%) + Domains 1, 4, 5 (18% each).
   - `AB-620`: Start with Domain 2 Copilot Studio Integration & Extension (**44%**) + Domain 1 (33%).
3. **Benchmark before paying `$150–$400` in exam fees**: Run a domain-weighted diagnostic early to find your highest-weight blind spots, then re-test under timed conditions before scheduling Pearson VUE.

---

## Free Companion Study Tools & Practice Diagnostics

This repository is maintained alongside **[NextGenCertPrep](https://nextgencertprep.com/)**, an independent exam-preparation platform built around the exact 2026–2027 blueprints above. Everything below is **$0 and requires zero login**:

- **Weighted 10-Question Diagnostics (instant official-scale score prediction + per-domain readiness bars)**:
  - [SY0-801 Free Diagnostic](https://nextgencertprep.com/sy0-801/diagnostic/) · [Change Guide](https://nextgencertprep.com/sy0-801/learn/) · [Timed Mock](https://nextgencertprep.com/sy0-801/mock-exam/)
  - [MLA-C02 Free Diagnostic](https://nextgencertprep.com/mla-c02/diagnostic/) · [Change Guide](https://nextgencertprep.com/mla-c02/learn/) · [Timed Mock](https://nextgencertprep.com/mla-c02/mock-exam/)
  - [GH-600 Free Diagnostic](https://nextgencertprep.com/gh-600/diagnostic/) · [Change Guide](https://nextgencertprep.com/gh-600/learn/) · [Timed Mock](https://nextgencertprep.com/gh-600/mock-exam/)
  - [AB-620 Free Diagnostic](https://nextgencertprep.com/ab-620/diagnostic/) · [Change Guide](https://nextgencertprep.com/ab-620/learn/) · [Timed Mock](https://nextgencertprep.com/ab-620/mock-exam/)
- **Free Interactive Quick-Reference Drills ([All Tools](https://nextgencertprep.com/tools/))**:
  - [SY0-801 Security Acronyms Quiz](https://nextgencertprep.com/tools/sy0-801-acronyms-quiz/) — Rapid flash drill covering SSE, ZTNA, SOAR, PKI, and adversarial AI acronyms.
  - [Common Network Ports & Protocols Quiz](https://nextgencertprep.com/tools/common-ports-quiz/) — Secure vs. legacy ports and protocol pairings for Security+ PBQs.
  - [MLA-C02 AWS AI/ML Service Picker](https://nextgencertprep.com/tools/mla-c02-aws-service-picker/) — Interactive scenario-to-service selector across Bedrock, SageMaker AI, Glue, and Guardrails.
  - [GH-600 MCP & Guardrails Cheat Sheet](https://nextgencertprep.com/tools/gh-600-mcp-cheat-sheet/) — Quick reference for MCP transports, schema hygiene, `pass^k` evals, and HITL policy gates.

---

## Contributing & Strict Anti-Dump Policy

Pull requests are welcome for:
- Official blueprint updates, GA date revisions, or newly published objective clarifications.
- Fixing typos, clarifying architectural distinctions, or adding public vendor documentation links.

**Zero-Tolerance Policy on Exam Dumps:** Do **not** submit actual exam questions, NDA-protected screenshots, recalled test items, or links to brain-dump sites. Any PR containing confidential exam material will be closed and removed immediately.

Questions or errata? Open an issue or email `support@nextgencertprep.com`.

---

## Independence & Trademark Disclaimer

> **Independent Study Resource:** This repository and NextGenCertPrep (`https://nextgencertprep.com`) are independent educational resources and are **not affiliated with, sponsored by, or endorsed by CompTIA, Amazon Web Services (AWS), GitHub, or Microsoft**. All certification names, exam codes (`SY0-801`, `SY0-701`, `MLA-C02`, `MLA-C01`, `GH-600`, `GH-300`, `AB-620`), and product names are trademarks of their respective owners. All checklists and study notes are original syntheses compiled from publicly available exam objectives.

Licensed under the [MIT License](LICENSE).
