# CCA-F / CCAR-F study checklist for Claude Certified Architect – Foundations

Reviewed December 22, 2026 against the [Claude Certified Architect – Foundations Exam Guide (v1.2 · December 2026)](https://cc.sj-cdn.net/instructor/34hhd92iyp94a0gtbr15cy5jk/public/1796944047/Claude+Certified+Architect+-+Foundations+Exam+Guide+%28v1.2%29.pdf) (officially coded **CCAR-F** and widely searched as **CCA-F**). The guide lists 60 scenario-based questions in 120 minutes across four scenarios, a scaled passing score of 720/1000, and US$125 exam fee (confirm access and price with Anthropic before booking).

The five percentages below follow the published v1.2 blueprint. The checkboxes are original review prompts.

## 1. Agentic Architecture & Orchestration (27%)

- [ ] Decide when a deterministic workflow should stay in application code versus when to delegate steps to an autonomous Claude agent loop.
- [ ] Map subagent delegation boundaries: what state passes into a subagent, what evidence returns, and who owns error handling or retries.
- [ ] Identify where lifecycle hooks must enforce invariants even if a model skips or reorders a step.
- [ ] Practice: [Domain 1 lesson + 3 interactive scenarios](https://nextgencertprep.com/ccar-f/domain-1-agentic-architecture-orchestration/?utm_source=github&utm_medium=referral&utm_campaign=ccar_f_checklist)

## 2. Tool Design & MCP Integration (18%)

- [ ] Separate tool descriptions (which help the model choose a tool) from host-side authorization and input validation (which enforce security boundaries).
- [ ] Design clear MCP server boundaries: read-only resources vs. validated side-effecting tools, schema constraints, and error messages that help the agent recover safely.
- [ ] Practice: [Domain 2 lesson + 3 interactive scenarios](https://nextgencertprep.com/ccar-f/domain-2-tool-design-mcp-integration/?utm_source=github&utm_medium=referral&utm_campaign=ccar_f_checklist)

## 3. Claude Code Configuration & Workflows (20%)

- [ ] Structure team-shared instructions in `CLAUDE.md`, reusable agent skills, and plan-mode review checkpoints for repository changes.
- [ ] Decide which tasks belong in interactive developer loops versus headless CI/CD checks with scoped permissions.
- [ ] Practice: [Domain 3 lesson + 3 interactive scenarios](https://nextgencertprep.com/ccar-f/domain-3-claude-code-configuration-workflows/?utm_source=github&utm_medium=referral&utm_campaign=ccar_f_checklist)

## 4. Prompt Engineering & Structured Output (20%)

- [ ] Enforce strict JSON schemas (via tool schemas / structured outputs) with explicit validation and fallback paths when extracting structured data.
- [ ] Use targeted multi-shot examples to resolve edge-case classification ambiguity without bloating the prompt.
- [ ] Practice: [Domain 4 lesson + 3 interactive scenarios](https://nextgencertprep.com/ccar-f/domain-4-prompt-engineering-structured-output/?utm_source=github&utm_medium=referral&utm_campaign=ccar_f_checklist)

## 5. Context Management & Reliability (15%)

- [ ] Prevent context drift across long multi-turn workflows through structured summaries, selective retrieval, and prompt caching of stable prefixes.
- [ ] Design deterministic grounding and verification checks to catch unsupported claims before acting on model output.
- [ ] Practice: [Domain 5 lesson + 3 interactive scenarios](https://nextgencertprep.com/ccar-f/domain-5-context-management-reliability/?utm_source=github&utm_medium=referral&utm_campaign=ccar_f_checklist)

## Check your reasoning

A running Claude agent requests a tool that issues a refund. The tool's description says "Only call after a manager approves." Where must the authorization check be enforced?

<details>
<summary>Show the explanation</summary>

In the application/host client (and backing service) before executing the tool. A well-written tool description guides model selection, but it cannot enforce authorization or stop a prompt-injected or mistaken call.

</details>

## Optional free practice & Anki deck

NextGenCertPrep maintains this checklist independently of Anthropic. Import the [24-card Claude Certifications Anki deck (.apkg)](../anki/claude-certified-architect-developer-flashcards.apkg) ([TSV](../anki/claude-flashcards.tsv)), open the [Claude MCP & Guardrails Pattern Picker](https://nextgencertprep.com/tools/claude-mcp-tool-boundary-picker/?utm_source=github&utm_medium=referral&utm_campaign=claude_picker), drill [CLAUDE.md, Rules, Skills & Hooks](https://nextgencertprep.com/ccar-f/topics/claude-md-rules-hooks/?utm_source=github&utm_medium=referral&utm_campaign=ccar_f_checklist), check the [Claude Partner Academy Registration & Exam Logistics Guide](https://nextgencertprep.com/ccar-f/topics/partner-academy-registration-guide/?utm_source=github&utm_medium=referral&utm_campaign=ccar_f_checklist), try the [Claude Certified Architect practice exam checks](https://nextgencertprep.com/claude-certified-architect-practice-exam/?utm_source=github&utm_medium=referral&utm_campaign=ccar_f_checklist), compare [CCAR-F vs CCDV-F](https://nextgencertprep.com/ccar-f-vs-ccdv-f/?utm_source=github&utm_medium=referral&utm_campaign=ccar_f_checklist) or [CCAR-F vs CCAR-P](https://nextgencertprep.com/ccar-f-vs-ccar-p/?utm_source=github&utm_medium=referral&utm_campaign=ccar_f_checklist), or take the zero-login [CCAR-F 10-question diagnostic](https://nextgencertprep.com/ccar-f/diagnostic/?utm_source=github&utm_medium=referral&utm_campaign=ccar_f_checklist).

---

[All checklists](../README.md) · [CCAR-P](claude-ccar-p-blueprint.md) · [CCDV-F](claude-ccdv-f-blueprint.md) · [GCP Gen AI Leader](google-cloud-genai-leader-blueprint.md) · [MIT License](../LICENSE)
