# GH-600 study checklist for GitHub Certified: Agentic AI Developer

Reviewed December 21, 2026 against the [GH-600 study guide](https://learn.microsoft.com/en-us/credentials/certifications/resources/study-guides/gh-600). The [certification page](https://learn.microsoft.com/en-us/credentials/certifications/agentic-ai-developer/) lists 120 minutes. Check the price for your testing region and allow for interactive tasks.

If you studied [GH-300](https://learn.microsoft.com/en-us/credentials/certifications/resources/study-guides/gh-300), keep your notes on responsible Copilot use. For GH-600, follow one job through planning, tool use, review and recovery. The six ranges below describe the published skill areas. The checkboxes are examples to practice.

## 1. Architecture and the development lifecycle (15–20%)

- [ ] Choose one step between an issue and a pull request that an agent could own. Define its input, expected output and acceptance criteria.
- [ ] Separate the proposed plan from its execution. Identify who reviews it and which artifact records the decision.

## 2. Tools and execution environments (20–25%)

- [ ] List the tools needed for a task and the repository or branch each may use.
- [ ] Explain how a Model Context Protocol (MCP) registry helps people find servers, how an allow list restricts choices and which actions the agent may perform.
- [ ] Given an unavailable tool, decide whether to retry, restore an earlier state or ask a person to intervene.

## 3. Memory and task state (10–15%)

- [ ] Separate temporary working notes from decisions that must survive a restart. Choose when old information should expire.
- [ ] Resume a paused task from a saved record. Check which steps have already completed and whether a decision has changed since the pause.

## 4. Evaluation and improvement (15–20%)

- [ ] Pair one measurable outcome with a quality check. For a documentation change, consider both passing link checks and whether a new reader can follow the instructions.
- [ ] Compare the plan, tool results and final output. Locate the first departure from the expected behavior and retest after changing one factor.

## 5. Coordinating several agents (15–20%)

- [ ] Split independent work between two agents and define who resolves disagreements or edits to the same file.
- [ ] Decide how to recover from a stalled handoff. Preserve what was completed, who owns the remaining work and how to replace a worker safely.

## 6. Approval and accountability (10–15%)

- [ ] Classify an action by its consequences. Decide when a person must approve it and where that requirement is enforced.
- [ ] Explain which permissions a reviewer needs and what record should survive a sensitive decision.

## Check your reasoning

A documentation agent proposes a change. After a restart, it opens a second pull request even though the first is still open. The plan and permissions are correct. What should you check first?

<details>
<summary>Show the explanation</summary>

Look for the first pull request's identifier in the saved task state and check whether the resumed run consulted it. The duplicate appears at the handoff between runs. Granting additional permissions would leave that information gap in place.

</details>

## Optional practice, focused topic guides & Anki deck

NextGenCertPrep maintains this checklist independently of GitHub and Microsoft. Import the [24-card GH-600 Anki deck (.apkg)](../anki/gh-600-agentic-ai-flashcards.apkg) ([TSV](../anki/gh-600-flashcards.tsv)), watch the [50-second pass@5 vs pass^5 Short](https://youtube.com/shorts/hpHzxtYfMcQ) or [62-second MCP guardrails walkthrough](https://youtu.be/M73wOSHJd7U), try a free [tool-use example](https://nextgencertprep.com/gh-600/learn/?utm_source=github&utm_medium=referral&utm_campaign=gh_600_checklist#example-D2) or review [MCP permissions and approvals](https://nextgencertprep.com/tools/gh-600-mcp-cheat-sheet/?utm_source=github&utm_medium=referral&utm_campaign=gh_600_anki) without signing in.

Focused single-topic drills (3 original interactive questions each, zero sign-up):
- [MCP Primitives, stdio Hygiene & OAuth 2.1 (20–25%)](https://nextgencertprep.com/gh-600/topics/mcp-permissions-oauth/?utm_source=github&utm_medium=referral&utm_campaign=gh_600_checklist)
- [Durable Checkpoints, Idempotent Recovery & Multi-Agent Control](https://nextgencertprep.com/gh-600/topics/checkpoints-multi-agent/?utm_source=github&utm_medium=referral&utm_campaign=gh_600_checklist)
- [Agent Evaluation (pass@k vs. pass^k), Traces & Guardrails](https://nextgencertprep.com/gh-600/topics/evaluation-pass-k-guardrails/?utm_source=github&utm_medium=referral&utm_campaign=gh_600_checklist)
- [GH-600 Exam Format, Pass Mark & 4-Week Study Plan](https://nextgencertprep.com/gh-600/topics/exam-guide-format-study-plan/?utm_source=github&utm_medium=referral&utm_campaign=gh_600_checklist)
- [GitHub GH-600 vs. GH-300 Comparison](https://nextgencertprep.com/gh-600/topics/gh-600-vs-gh-300/?utm_source=github&utm_medium=referral&utm_campaign=gh_600_checklist) · [Verified Official Sources](https://nextgencertprep.com/content-sources/?utm_source=github&utm_medium=referral&utm_campaign=gh_600_checklist)
- [AB-620 vs. GH-600 Exam Rules (Why GH-600 Is Closed-Book), Retake & Renewal](https://nextgencertprep.com/ab-620/topics/open-book-retake-free-renewal/?utm_source=github&utm_medium=referral&utm_campaign=gh_600_checklist) · [8-Exam Cost & Retake Planner](https://nextgencertprep.com/tools/exam-cost-retake-planner/?utm_source=github&utm_medium=referral&utm_campaign=gh_600_checklist)

---

[All checklists](../README.md) · [SY0-801](sy0-801-vs-sy0-701.md) · [MLA-C02](aws-mla-c02-blueprint.md) · [AB-620](microsoft-ab-620-blueprint.md) · [MIT License](../LICENSE)
