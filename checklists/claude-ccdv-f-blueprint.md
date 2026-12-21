# CCDV-F study checklist for Claude Certified Developer – Foundations

Reviewed December 21, 2026 against the [Claude Certified Developer – Foundations Exam Guide (v1.1 · December 7, 2026)](https://cc.sj-cdn.net/instructor/6nizmqk8tpzpfjvt6qmmav7rh/public/1794946771/Claude_Certified_Developer_-_Foundations_Exam_Guide_Updated_Dec_7.pdf). The guide lists 70 questions (60 scored, 10 unscored) in 120 minutes, scaled passing score 720/1000, and US$125 exam fee.

## 1. Agents and Workflows (17%)

- [ ] Trace a multi-step agent loop from user request through tool execution, validation failure, retry budget, and termination condition.
- [ ] Practice: [Domain 1 lesson + 3 interactive scenarios](https://nextgencertprep.com/ccdv-f/domain-1-agents-workflows/?utm_source=github&utm_medium=referral&utm_campaign=ccdv_f_checklist)

## 2. Applications and Integration (20% — largest domain)

- [ ] Handle Messages API streaming, rate-limit backoff (`429`), idempotency, and structured state persistence across turns.
- [ ] Practice: [Domain 2 lesson + 3 interactive scenarios](https://nextgencertprep.com/ccdv-f/domain-2-applications-integration/?utm_source=github&utm_medium=referral&utm_campaign=ccdv_f_checklist)

## 3. Claude Code (8%)

- [ ] Configure project-level instructions, slash workflows, and reviewable edits in Claude Code without loosening repository safety checks.
- [ ] Practice: [Domain 3 lesson + 3 interactive scenarios](https://nextgencertprep.com/ccdv-f/domain-3-claude-code/?utm_source=github&utm_medium=referral&utm_campaign=ccdv_f_checklist)

## 4. Eval, Testing, and Debugging (10%)

- [ ] Convert production failures into reproducible regression test cases that record prompt, model version, and tool configuration together.
- [ ] Practice: [Domain 4 lesson + 3 interactive scenarios](https://nextgencertprep.com/ccdv-f/domain-4-eval-testing-debugging/?utm_source=github&utm_medium=referral&utm_campaign=ccdv_f_checklist)

## 5. Model Selection and Optimization (12%)

- [ ] Balance capability, latency, token cost, and batch/caching options across Claude model tiers for concrete engineering tasks.
- [ ] Practice: [Domain 5 lesson + 3 interactive scenarios](https://nextgencertprep.com/ccdv-f/domain-5-model-selection-optimization/?utm_source=github&utm_medium=referral&utm_campaign=ccdv_f_checklist)

## 6. Prompt and Context Engineering (15%)

- [ ] Separate system rules from untrusted user/document input, structure XML/JSON boundaries, and prune stale context safely.
- [ ] Practice: [Domain 6 lesson + 3 interactive scenarios](https://nextgencertprep.com/ccdv-f/domain-6-prompt-context-engineering/?utm_source=github&utm_medium=referral&utm_campaign=ccdv_f_checklist)

## 7. Security and Safety (8%)

- [ ] Mitigate prompt injection in retrieved documents, validate tool arguments in code, and keep secrets out of prompts and logs.
- [ ] Practice: [Domain 7 lesson + 3 interactive scenarios](https://nextgencertprep.com/ccdv-f/domain-7-security-safety/?utm_source=github&utm_medium=referral&utm_campaign=ccdv_f_checklist)

## 8. Tools and MCP (10%)

- [ ] Define minimal tool schemas, parse `tool_use` / `tool_result` blocks cleanly, and connect MCP servers with least-privilege scopes.
- [ ] Practice: [Domain 8 lesson + 3 interactive scenarios](https://nextgencertprep.com/ccdv-f/domain-8-tools-mcp/?utm_source=github&utm_medium=referral&utm_campaign=ccdv_f_checklist)

## Check your reasoning

A prompt edit fixes yesterday's bug on one example. What makes that fix safe to ship?

<details>
<summary>Show the explanation</summary>

Add the failing input and nearby edge cases to a reproducible regression suite, record prompt + model version + tool config, and compare the new run against the previous baseline across the entire suite—not just one manually checked case.

</details>

## Optional free practice & Anki deck

Import the [24-card Claude Certifications Anki deck (.apkg)](../anki/claude-certified-architect-developer-flashcards.apkg) ([TSV](../anki/claude-flashcards.tsv)), open the [Claude MCP & Guardrails Pattern Picker](https://nextgencertprep.com/tools/claude-mcp-tool-boundary-picker/?utm_source=github&utm_medium=referral&utm_campaign=claude_picker), drill [Claude Prompt Caching, Message Batches & Rate Limits](https://nextgencertprep.com/ccdv-f/topics/prompt-caching-batches-rate-limits/?utm_source=github&utm_medium=referral&utm_campaign=ccdv_f_checklist), try the [Claude Certified Developer practice exam checks](https://nextgencertprep.com/claude-certified-developer-practice-exam/?utm_source=github&utm_medium=referral&utm_campaign=ccdv_f_checklist), compare [CCAR-F vs CCDV-F](https://nextgencertprep.com/ccar-f-vs-ccdv-f/?utm_source=github&utm_medium=referral&utm_campaign=ccdv_f_checklist), take the zero-login [CCDV-F 10-question diagnostic](https://nextgencertprep.com/ccdv-f/diagnostic/?utm_source=github&utm_medium=referral&utm_campaign=ccdv_f_checklist), or try the [timed practice set](https://nextgencertprep.com/ccdv-f/mock-exam/?utm_source=github&utm_medium=referral&utm_campaign=ccdv_f_checklist).

---

[All checklists](../README.md) · [CCAR-F](claude-ccar-f-blueprint.md) · [CCAR-P](claude-ccar-p-blueprint.md) · [GCP Gen AI Leader](google-cloud-genai-leader-blueprint.md) · [MIT License](../LICENSE)
