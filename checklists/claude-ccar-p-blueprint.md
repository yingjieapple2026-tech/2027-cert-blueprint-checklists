# CCAR-P study checklist for Claude Certified Architect – Professional

Reviewed December 21, 2026 against the [Claude Certified Architect – Professional Exam Guide (v1.1 · December 7, 2026)](https://cc.sj-cdn.net/instructor/6nizmqk8tpzpfjvt6qmmav7rh/public/1794946420/Claude_Certified_Architect_-_Professional_Exam_Guide_Updated_Dec_7.pdf). The guide lists 70 questions (60 scored, 10 unscored) in 120 minutes, scaled passing score 720/1000, and US$175 exam fee (confirm details with Anthropic before booking).

## 1. Solution Design and Architecture (18%)

- [ ] Compare two production designs under the same latency, error budget, approval queue capacity, and cost ceiling.
- [ ] Practice: [Domain 1 lesson + 3 interactive scenarios](https://nextgencertprep.com/ccar-p/domain-1-solution-design-architecture/?utm_source=github&utm_medium=referral&utm_campaign=ccar_p_checklist)

## 2. Claude Models, Prompting, and Context Engineering (13%)

- [ ] Match model tiers to workload constraints, manage long-context budgets, and keep prompt caches warm across enterprise traffic.
- [ ] Practice: [Domain 2 lesson + 3 interactive scenarios](https://nextgencertprep.com/ccar-p/domain-2-models-prompting-context/?utm_source=github&utm_medium=referral&utm_campaign=ccar_p_checklist)

## 3. Integration (21% — largest domain)

- [ ] Design fault-tolerant enterprise integrations across identity providers, MCP servers, internal APIs, and fallback dependencies.
- [ ] Trace where identity is verified and how a retrieval or downstream dependency failure surfaces cleanly in telemetry.
- [ ] Practice: [Domain 3 lesson + 3 interactive scenarios](https://nextgencertprep.com/ccar-p/domain-3-integration/?utm_source=github&utm_medium=referral&utm_campaign=ccar_p_checklist)

## 4. Evaluation, Testing, and Optimization (17%)

- [ ] Build golden regression datasets before upgrading prompts, tools, or Claude model versions; measure both quality and cost/latency regressions.
- [ ] Practice: [Domain 4 lesson + 3 interactive scenarios](https://nextgencertprep.com/ccar-p/domain-4-evaluation-testing-optimization/?utm_source=github&utm_medium=referral&utm_campaign=ccar_p_checklist)

## 5. Governance, Safety, and Risk Management (16%)

- [ ] Define data residency, PII redaction, audit logging, and kill-switch authority for production rollouts.
- [ ] Practice: [Domain 5 lesson + 3 interactive scenarios](https://nextgencertprep.com/ccar-p/domain-5-governance-safety-risk/?utm_source=github&utm_medium=referral&utm_campaign=ccar_p_checklist)

## 6. Stakeholder Communication and Lifecycle Management (7%)

- [ ] Translate model evaluation metrics into operational SLAs, rollout gates, and executive risk trade-offs.
- [ ] Practice: [Domain 6 lesson + 3 interactive scenarios](https://nextgencertprep.com/ccar-p/domain-6-stakeholder-communication-lifecycle/?utm_source=github&utm_medium=referral&utm_campaign=ccar_p_checklist)

## 7. Developer Productivity and Operational Enablement (8%)

- [ ] Standardize Claude Code templates, shared eval harnesses, and runbooks so teams ship safely without bespoke one-offs.
- [ ] Practice: [Domain 7 lesson + 3 interactive scenarios](https://nextgencertprep.com/ccar-p/domain-7-developer-productivity-operations/?utm_source=github&utm_medium=referral&utm_campaign=ccar_p_checklist)

## Check your reasoning

A pilot assistant meets its p95 latency target, but every exception routes to a single human reviewer. Will swapping to a faster model allow the system to scale?

<details>
<summary>Show the explanation</summary>

No. Estimate exceptions per hour at peak load against reviewer capacity and include queue wait time in the end-to-end SLA. A faster model cannot clear a human approval bottleneck—and can even fill the queue faster.

</details>

## Optional free practice & Anki deck

Import the [24-card Claude Certifications Anki deck (.apkg)](../anki/claude-certified-architect-developer-flashcards.apkg) ([TSV](../anki/claude-flashcards.tsv)), take the zero-login [CCAR-P 10-question diagnostic](https://nextgencertprep.com/ccar-p/diagnostic/?utm_source=github&utm_medium=referral&utm_campaign=ccar_p_checklist), or review the [CCAR-P study guide](https://nextgencertprep.com/ccar-p/learn/?utm_source=github&utm_medium=referral&utm_campaign=ccar_p_checklist).

---

[All checklists](../README.md) · [CCAR-F](claude-ccar-f-blueprint.md) · [CCDV-F](claude-ccdv-f-blueprint.md) · [GCP Gen AI Leader](google-cloud-genai-leader-blueprint.md) · [MIT License](../LICENSE)
