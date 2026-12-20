# GitHub Certified: Agentic AI Developer (`GH-600`) Blueprint Checklist

> **Exam Status:** Late-2026 Certification (Pearson VUE / Microsoft Learn)  
> **Official Fee:** `$165 USD` · **Passing Score:** `700 / 1000` · **Length:** `60 questions` (scenario & architecture MCQ) · `120 minutes`  
> **Free Interactive Practice (Zero Login):** [10-Q Weighted Diagnostic](https://nextgencertprep.com/gh-600/diagnostic/) · [GH-600 Study Guide](https://nextgencertprep.com/gh-600/learn/) · [GH-600 MCP & Guardrails Cheat Sheet](https://nextgencertprep.com/tools/gh-600-mcp-cheat-sheet/)

---

## `GH-600` vs. `GH-300` (GitHub Copilot): Scope Difference

`GH-600` is **not** an IDE autocomplete exam—it tests production architecture, Model Context Protocol (`MCP`), durable execution, trajectory evaluation, multi-agent topologies, and deterministic guardrails:

| Area | `GH-300` (GitHub Copilot) | `GH-600` (Agentic AI Developer) |
| :--- | :--- | :--- |
| **Core Scope** | Individual developer IDE completions & inline chat | Autonomous tool-calling & multi-agent software systems |
| **External Systems** | Built-in editor context & manual copy/paste | **MCP servers**, strict JSON Schema tool contracts & sandboxed execution (`22%`) |
| **Quality Assurance** | Manual developer code review | Automated trajectory eval harnesses, `pass^k` consistency & CI regression gates (`18%`) |
| **State & Topology** | Single ephemeral chat thread | Checkpointed durable state, context compaction & multi-agent orchestration (`30%` combined) |
| **Safety & Audit** | Content exclusions & license filters | Code-enforced policy boundaries, HITL mutation gates & OpenTelemetry audit trails (`12%`) |

---

## Domain 1 · Prepare Agent Architecture & SDLC Processes (`18%`)

- [ ] **Workflow vs. Agent Decision Boundary:** Choose deterministic code/DAGs for fixed, well-specified business logic, single-step structured LLM calls for bounded classification/extraction, and autonomous agent loops only when open-ended exploration or multi-step tool discovery is genuinely needed.
- [ ] **Bounded Execution Budgets:** Define hard termination criteria, maximum step/iteration caps, token ceilings, wall-clock timeouts, and typed JSON output contracts before deploying any autonomous loop.
- [ ] **Layered Repository Agent Specifications:** Structure `.github/copilot-instructions.md`, path-scoped instruction files, and reusable prompt/agent definitions to enforce coding conventions, build commands, and security invariants consistently across repos.
- [ ] **SDLC & CI/CD Integration:** Subject agent-authored pull requests to the exact same branch protections, SAST/lint checks, secret scanning, unit/integration test suites, and required human code reviews as human commits.
- [ ] **Task Decomposition:** Break ambiguous tickets into independently verifiable sub-goals with explicit acceptance criteria and rollback safety.

> **Exam Trap:** Adopting an autonomous ReAct loop for a fixed, deterministic workflow (e.g., validating a JSON invoice and writing a SQL row) adds latency, cost, and failure modes—use deterministic orchestration with targeted structured LLM calls instead.

---

## Domain 2 · Implement Tool Use & Environment Interaction / MCP (`22%` — Highest Weight)

- [ ] **High-Signal Tool Contract Design:** Author narrow, single-purpose tools with strict JSON Schema types, `enum` constraints, explicit required fields, unambiguous descriptions, and minimal parameter nesting.
- [ ] **Model Context Protocol (`MCP`) Primitives:** Differentiate when to expose:
  - [ ] **Tools** (model-controlled executable actions/queries with side-effect annotations)
  - [ ] **Resources** (application-controlled read-only URI data/context feeds)
  - [ ] **Prompts** (user-controlled reusable workflow templates)
- [ ] **MCP Transport & Authentication:**
  - [ ] Select **local `stdio`** transport for developer-local CLI/IDE subprocess tools vs. **remote Streamable HTTP** for shared multi-tenant servers.
  - [ ] Enforce per-tool OAuth/token scoping, short-lived credentials, audience validation, and tenant isolation on remote MCP servers.
- [ ] **Context Pollution & Schema Bloat Prevention:** Curate toolsets per workflow phase rather than loading 100+ tools simultaneously; paginate, filter, or summarize large responses instead of dumping raw megabyte payloads into the context window.
- [ ] **Actionable Structured Error Handling:** Return concise, machine-readable error payloads specifying error code, offending parameter, and whether the call is retryable (rather than raw stack traces or bare HTTP 500 strings that trigger hallucinated retry loops).
- [ ] **Execution Sandboxing:** Run untrusted code/shell tools inside ephemeral containers with non-root UID, read-only root filesystems, CPU/memory quotas, and strict network egress allowlists.

> **Exam Trap:** Returning an opaque `500 Internal Server Error` or a 200-line raw stack trace causes models to spin or guess invalid arguments—return a compact structured error stating what constraint failed and whether retrying with corrected parameters is valid.

---

## Domain 3 · Manage Memory, State & Execution (`12%`)

- [ ] **Three-Tier Memory Separation:** Distinguish:
  - [ ] **Working Memory** (active LLM context window for current turn)
  - [ ] **Durable Session State / Checkpoints** (persisted workflow state enabling pause/resume across crashes or human approvals)
  - [ ] **Long-Term Episodic & Semantic Memory** (indexed cross-session facts, preferences, or prior run outcomes with provenance & TTL)
- [ ] **Context Compaction Without Instruction Drift:** Prune verbose intermediate tool outputs and apply rolling structured summaries while **pinning** system constraints, user goals, and active safety invariants so truncation never drops core rules.
- [ ] **Crash Recovery & Idempotency:** Persist step checkpoints before/after side-effecting calls and enforce **idempotency keys** on mutating tools (tickets, payments, PRs, deployments) so retries or replays never duplicate external mutations.
- [ ] **Stale Memory & Conflict Governance:** Version stored memories, expire outdated facts, and scope cross-session memory strictly per user/tenant boundary to prevent cross-tenant data leakage.

> **Exam Trap:** Blindly dropping the oldest messages from a sliding context window frequently evicts original user constraints or safety requirements—pin immutable task invariants outside the rolling history and compact bulky intermediate tool chatter instead.

---

## Domain 4 · Perform Evaluation, Error Analysis & Tuning (`18%`)

- [ ] **Hybrid Grader Design:** Pair **deterministic graders** (unit tests, compiler checks, JSON Schema/AST validators, exact tool-call assertions) for verifiable behavior with **calibrated LLM-as-a-Judge rubrics** (validated against human gold labels) for open-ended reasoning quality.
- [ ] **Stochastic Reliability Metrics (`pass@k` vs. `pass^k`):**
  - [ ] `pass@k` measures whether at least 1 of `k` attempts succeeds (useful for coding exploration with verification).
  - [ ] `pass^k` measures whether **all `k` attempts succeed consistently** (critical for reliable production automation).
- [ ] **Operational Telemetry:** Track task success rate alongside token cost, step/tool-call count, recovery rate, and p95 latency.
- [ ] **Systematic Trajectory Error Analysis:** Inspect full step-by-step traces to attribute failures accurately across **retrieval misses**, **ambiguous tool schemas**, **missing environment constraints**, or **model reasoning errors** before rewriting prompts or swapping models.
- [ ] **Regression Datasets & Safe Rollout:** Convert real production failures into golden + adversarial regression suites wired into CI; roll out prompt/tool/model updates via **offline eval gates → shadow mode → canary cohorts** with automated rollback thresholds.

> **Exam Trap:** Celebrating a single passing test (`pass@1` on a tiny happy-path dataset) masks production variance—for autonomous workflows, track multi-trial consistency (`pass^k`) across golden and adversarial cases.

---

## Domain 5 · Orchestrate Multi-Agent Coordination (`18%`)

- [ ] **Topology Selection:**
  - [ ] **Supervisor / Coordinator-Worker:** Dynamic task decomposition and synthesis across specialist sub-agents.
  - [ ] **Deterministic DAG / Pipeline:** Fixed, auditable multi-stage workflows (e.g., Plan → Implement → Test → Security Review).
  - [ ] **Peer Handoff:** Stateful transfer of control between domain specialists when explicit routing criteria match.
  - [ ] **Parallel Fan-Out / Fan-In (Map-Reduce):** Concurrent independent reviews, searches, or repo shard analyses merged by an aggregator.
- [ ] **Context Isolation & Typed Handoffs:** Pass minimal, typed handoff envelopes containing only scoped artifacts and clear schemas—avoid broadcasting the entire raw coordinator transcript to every specialist (prevents quadratic token bloat and noise).
- [ ] **Loop & Deadlock Prevention:** Enforce max-hop counters, visited-agent cycle detection, per-subagent timeouts, and global cost/step budgets to stop agent-to-agent ping-pong loops.
- [ ] **Partial Failure & Conflict Reconciliation:** Handle specialist timeouts or conflicting verdicts via deterministic tie-breaking rules, circuit breakers, fallback specialists, or escalation to a human reviewer.

> **Exam Trap:** Sharing the full raw conversation history across five specialist sub-agents explodes latency/cost and degrades accuracy through cross-domain distraction—isolate sub-agent scratchpads and exchange concise typed handoff envelopes.

---

## Domain 6 · Implement Guardrails & Accountability (`12%`)

- [ ] **Code-Enforced Security Boundaries:** Enforce authorization, RBAC, parameter allowlists, path containment, and schema validation in **application/MCP server code**—treat natural-language system prompts as guidance/defense-in-depth, never as a hard security boundary.
- [ ] **Human-in-the-Loop (`HITL`) Approval Gates:** Require explicit out-of-band human confirmation before irreversible or high-blast-radius side effects (production deploys, destructive deletions, external emails, permission changes, financial operations).
- [ ] **Indirect Prompt Injection Defense:** Separate untrusted external data planes (GitHub issues, PR comments, web scrapes, retrieved docs) from privileged tool execution; validate tool calls against policy regardless of text found inside retrieved content.
- [ ] **Tamper-Evident Audit Trails:** Emit structured **OpenTelemetry** traces and immutable audit logs recording triggering actor identity, delegated permission scope, model/prompt version, exact tool inputs/outputs, and HITL approval signatures.
- [ ] **Secret & Data Loss Prevention:** Scrub credentials/PII before sending prompts to external models and never inject raw secrets directly into model context when a server-side token broker can perform authenticated calls on the agent's behalf.

> **Exam Trap:** Writing *"NEVER delete production databases"* in the system prompt is **not** a security control—remove destructive privileges from the agent's IAM/MCP credentials or enforce a deterministic code-level HITL approval gate.

---

## Free Companion Drills (Zero Login)

- **Measure your weighted `100–1000` readiness:** [Free 10-Q GH-600 Diagnostic](https://nextgencertprep.com/gh-600/diagnostic/)
- **Keep MCP & guardrail rules handy:** [GH-600 MCP & Guardrails Cheat Sheet](https://nextgencertprep.com/tools/gh-600-mcp-cheat-sheet/)
- **Read full domain breakdown:** [GH-600 Blueprint Study Guide](https://nextgencertprep.com/gh-600/learn/)
- **Practice timed scenario questions:** [GH-600 Timed Mock Exam](https://nextgencertprep.com/gh-600/mock-exam/)

---

*Independent study checklist compiled from publicly available exam objectives. Not affiliated with or endorsed by GitHub or Microsoft. Never use or share leaked exam questions.*
