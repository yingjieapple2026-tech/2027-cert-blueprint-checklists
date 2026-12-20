# Microsoft Certified: AI Agent Builder Associate (`AB-620`) Blueprint Checklist

> **Exam Status:** Major Microsoft Learn Study Guide Update Effective **December 18, 2026**  
> **Official Fee:** `$165 USD` · **Passing Score:** `700 / 1000` · **Length:** `60 questions` (case-study & Copilot Studio scenarios) · `120 minutes`  
> **Free Interactive Practice (Zero Login):** [10-Q Weighted Diagnostic](https://nextgencertprep.com/ab-620/diagnostic/) · [Dec 18 Update Guide](https://nextgencertprep.com/ab-620/learn/) · [AB-620 Timed Mock](https://nextgencertprep.com/ab-620/mock-exam/)

---

## What Changed in the December 18, 2026 `AB-620` Update

Microsoft's December 18, 2026 study guide revision concentrated **44% of the exam** on hands-on Microsoft Copilot Studio integration & extension, elevating autonomous event triggers, Model Context Protocol (`MCP`) servers, multi-agent delegation, and Microsoft Purview / Managed Environments governance:

| Domain | Domain Name | Weight | Key Shift in Dec 18, 2026 Syllabus |
| :--- | :--- | :---: | :--- |
| **Domain 1** | Plan & Configure Agent Solutions | **33%** | Sharper decision matrix across M365 Copilot declarative agents, Copilot Studio custom/autonomous agents, and Azure AI Foundry; Dataverse & Azure AI Search grounding; message capacity planning. |
| **Domain 2** | Integrate & Extend Agents in Copilot Studio | **44%** | **Dominant domain:** Generative Orchestration + deterministic Topics hybrid design, Autonomous Event Triggers, MCP tool servers, Agent Flows, and child/multi-agent delegation. |
| **Domain 3** | Test, Secure & Manage Agents | **23%** | Activity Map trace debugging, evaluation sets, Entra ID pass-through vs. maker auth audits, DLP connector boundaries, Purview MIP label inheritance, and Managed ALM pipelines. |

---

## Domain 1 · Plan & Configure Agent Solutions (`33%`)

- [ ] **Build-Path Selection Matrix:** Choose accurately among Microsoft's three primary agent paths:
  - [ ] **Declarative Agents in Microsoft 365 Copilot:** Best when users work natively inside M365 Copilot and only require scoped instructions, M365 knowledge grounding, and lightweight API plugins.
  - [ ] **Custom / Autonomous Agents in Microsoft Copilot Studio:** Best when requirements include autonomous event triggers, deterministic compliance Topics, multi-channel publishing (Teams, web, custom apps), Power Platform/MCP connectors, or multi-agent delegation.
  - [ ] **Custom-Engine Agents (Azure AI Foundry / Pro-Code SDK):** Best when teams require full control over custom orchestration loops, bring-your-own models, specialized fine-tuned LLMs, or custom hosting infrastructure.
- [ ] **Core Agent Configuration:** Author crisp system instructions, conversation starters, persona/tone guardrails, fallback behavior, and toggle **Generative Orchestration** appropriately while balancing grounding fidelity vs. response latency.
- [ ] **Enterprise Knowledge Grounding:**
  - [ ] Connect and scope **SharePoint sites/libraries**, **Dataverse tables**, uploaded reference documents, public websites, and **Azure AI Search** indexes.
  - [ ] Verify **Entra ID user pass-through authentication** so retrieval strictly inherits existing SharePoint/Dataverse ACLs (avoiding maker/service-account credentials that cause oversharing).
- [ ] **Consumption & Capacity Planning:** Estimate Copilot Studio message consumption across classic answers, generative answers, tenant graph grounding, and autonomous trigger actions; select between **Message Packs** and **Pay-As-You-Go** billing meters.

> **Exam Trap:** Adding a SharePoint library to a Copilot Studio agent with proper **Entra ID user authentication** respects each user's existing SharePoint permissions—oversharing occurs when makers mistakenly bind connections using shared maker/service credentials instead of end-user pass-through auth.

---

## Domain 2 · Integrate & Extend Agents in Copilot Studio (`44%` — Highest Weight)

- [ ] **Autonomous Event Triggers (`HEAVILY TESTED`):** Configure event-driven triggers (new SharePoint file, Dataverse row created/updated, incoming Outlook email, webhook/connector event) so agents execute proactive workflows end-to-end without waiting for a human chat message.
- [ ] **Hybrid Orchestration (Generative + Deterministic Topics):**
  - [ ] Enable **Generative Orchestration** to let the agent dynamically choose across knowledge sources, tools, and topics based on user intent and descriptions.
  - [ ] Author **Deterministic Topics** with structured nodes, entity extraction, slot filling, and conditional branching whenever compliance requires **verbatim legal disclosures**, fixed multi-step order, or strict human escalation paths.
- [ ] **Enterprise Tool & System Integration:**
  - [ ] Connect standard and premium **Power Platform Connectors** and **Custom OpenAPI Connectors** with proper authentication profiles.
  - [ ] Orchestrate deterministic multi-step automations via **Agent Flows** / Power Automate cloud flows with clear input/output schemas.
  - [ ] Integrate **Model Context Protocol (`MCP`) servers** in Copilot Studio to dynamically discover and invoke standardized enterprise tools.
  - [ ] Call **Azure AI Foundry** models and prompt tools for specialized extraction, classification, or domain-tuned reasoning.
- [ ] **Multi-Agent & Child-Agent Delegation:** Decompose complex enterprise scenarios into a parent orchestrator delegating scoped work to specialized **child agents** or connected domain agents with explicit handoff descriptions and clean context boundaries.
- [ ] **Rich Interaction & Multi-Channel Publishing:**
  - [ ] Build **Adaptive Cards** for structured interactive forms, approval cards, and clean data display inside chat.
  - [ ] Configure publishing, channel authentication, and distribution across **Microsoft Teams**, **Microsoft 365 Copilot**, and authenticated external/internal web portals.

> **Exam Trap:** Never rely purely on generative orchestration when regulatory or HR policy mandates **verbatim disclosure text** or an unskippable verification sequence—implement a deterministic Topic for the regulated steps.

---

## Domain 3 · Test, Secure & Manage Agents (`23%`)

- [ ] **Testing, Tracing & Evaluation:**
  - [ ] Inspect the **Copilot Studio Activity Map** to diagnose why an agent selected the wrong tool/topic, failed a connector call, or produced an ungrounded claim.
  - [ ] Create and run **automated evaluation sets** (test utterances, expected grounding/tool behaviors, regression checks) before promoting updates to production.
- [ ] **Identity, Auth & Oversharing Prevention:**
  - [ ] Configure **Microsoft Entra ID** authentication (Authenticate with Microsoft vs. Manual OAuth2) and audit connection references to prevent unintended elevated access.
  - [ ] Verify end-to-end inheritance of **Microsoft Purview Information Protection (MIP) sensitivity labels** so confidential files are not summarized into unauthorized channels.
- [ ] **Power Platform Governance & DLP Policies:**
  - [ ] Configure **Data Loss Prevention (`DLP`) policies** classifying connectors into **Business**, **Non-Business**, and **Blocked** buckets (preventing data flow between Business connectors like Dataverse/SharePoint and Non-Business/external endpoints).
  - [ ] Apply **Managed Environments** controls (maker sharing limits, solution checker enforcement, weekly admin digests, tenant isolation).
- [ ] **ALM & Solution Pipelines:**
  - [ ] Package agents, topics, flows, connection references, and **Environment Variables** (for API URLs, SharePoint sites, secret references) inside **Dataverse Solutions**.
  - [ ] Promote from `Dev` → `Test` → `Prod` via Power Platform Pipelines as **Managed Solutions** (never Unmanaged Solutions in Production) to support clean upgrades and rollback.
- [ ] **Production Analytics & Lifecycle Operations:** Monitor **Copilot Studio Analytics** KPIs—resolution rate, abandonment rate, escalation rate, CSAT, and billed message consumption—to prioritize knowledge updates and topic refinements.

> **Exam Trap:** Importing an **Unmanaged Solution** into Production prevents clean rollback and permits uncontrolled configuration drift—always export from `Dev` and deploy into `Test`/`Prod` as a **Managed Solution** parameterized with Environment Variables.

---

## Build-Path Quick Decision Matrix

| Enterprise Requirement | Recommended Microsoft Path |
| :--- | :--- |
| Internal M365 Copilot users querying SharePoint docs + 1 read-only API plugin | **Declarative Agent (M365 Copilot)** |
| Proactive email/Dataverse event triggers + Teams approvals + MCP connectors | **Copilot Studio Custom / Autonomous Agent** |
| Regulated customer support requiring verbatim disclosures + live agent handoff | **Copilot Studio (Hybrid Generative + Deterministic Topics)** |
| Custom fine-tuned OSS model, bespoke vector pipeline & full code orchestration | **Azure AI Foundry Custom-Engine Agent** |

---

## Free Companion Drills (Zero Login)

- **Benchmark your `100–1000` weighted readiness:** [Free 10-Q AB-620 Diagnostic](https://nextgencertprep.com/ab-620/diagnostic/)
- **Review full Dec 18 syllabus changes:** [AB-620 Blueprint & Update Guide](https://nextgencertprep.com/ab-620/learn/)
- **Simulate timed exam conditions:** [AB-620 Timed Mock Exam](https://nextgencertprep.com/ab-620/mock-exam/)
- **Browse all 4 free interactive study tools:** [NextGenCertPrep Tools](https://nextgencertprep.com/tools/)

---

*Independent study checklist compiled from publicly available exam objectives. Not affiliated with or endorsed by Microsoft. Never use or share leaked exam questions.*
