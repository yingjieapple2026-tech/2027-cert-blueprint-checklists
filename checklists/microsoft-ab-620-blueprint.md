# AB-620 study checklist for AI Agent Builder Associate

Reviewed December 21, 2026 against the [English AB-620 study guide](https://learn.microsoft.com/en-us/credentials/certifications/resources/study-guides/ab-620) dated December 18. Microsoft describes a transition to the Microsoft Copilot harness, previously called the GitHub Copilot harness. Check which interface your course uses and confirm the outline for your exam language.

The [certification page](https://learn.microsoft.com/en-us/credentials/certifications/ai-agent-builder-associate/) lists 120 minutes and regional pricing. [Microsoft explains why question counts can vary](https://learn.microsoft.com/en-us/credentials/support/exam-duration-exam-experience).

## What should I keep from older lessons?

Keep your evaluation and deployment exercises. Add a workflow with a human decision, a reusable skill and an explicit identity plan. Microsoft removed “Configure topics” as a separate objective in the [change log](https://learn.microsoft.com/en-us/credentials/certifications/resources/study-guides/ab-620#change-log). The change log describes what the exam covers. Check the product documentation separately for feature availability.

## 1. Planning, workflows and agent behavior (50–55%)

- [ ] Pick an audience, channel and identity. Explain which records the agent may read or change.
- [ ] Design a workflow with inputs, outputs, an approval step and a failure path. Locate a failed run.
- [ ] Create or upload a skill. Write instructions that explain when to call a tool or connected agent.
- [ ] Choose a model and decide which user context can be remembered safely.

## 2. Tools, data and connected agents (20–25%)

- [ ] Decide when a connector, a Model Context Protocol (MCP) server or an existing workflow should supply a tool.
- [ ] Compare the information the agent needs with the enterprise sources available to it.
- [ ] Connect an existing agent and define when the first agent should delegate a task.

## 3. Evaluation and deployment (25–30%)

- [ ] Create test cases for permission granted, permission denied and incomplete input.
- [ ] Select an evaluation method and compare two model candidates on the same cases.
- [ ] Add an existing agent to a solution. Choose environment variables for settings that change between deployments and plan a pipeline run.

## Check your reasoning

An employee travel assistant drafts a reimbursement request. A manager must approve it before the finance system receives it. Which part would you build first?

<details>
<summary>Show the explanation</summary>

Sketch the approval workflow and define what happens after rejection or timeout. Next, expose the workflow to the agent. Finally, test both approval and rejection. Connecting the finance system alone would leave the approval decision unspecified.

</details>

## Optional practice, focused topic guides & Anki deck

NextGenCertPrep maintains this checklist independently of Microsoft. Import the [24-card AB-620 Anki deck (.apkg)](../anki/ab-620-copilot-studio-flashcards.apkg) ([TSV](../anki/ab-620-flashcards.tsv)), watch the [48-second Dec 18 Planning & Workflow Approval Short](https://youtube.com/shorts/g04NIS_DST4) or [65-second escalation walkthrough](https://youtu.be/Hlo7d4xfS50), explore the [AB-620 Copilot Studio Pattern Picker](https://nextgencertprep.com/tools/ab-620-agent-pattern-picker/?utm_source=github&utm_medium=referral&utm_campaign=ab_620_picker), try the [planning example](https://nextgencertprep.com/ab-620/learn/?utm_source=github&utm_medium=referral&utm_campaign=ab_620_checklist#example-D1), take a [ten-question diagnostic](https://nextgencertprep.com/ab-620/diagnostic/?utm_source=github&utm_medium=referral&utm_campaign=ab_620_checklist) or use [ten different timed questions](https://nextgencertprep.com/ab-620/mock-exam/?utm_source=github&utm_medium=referral&utm_campaign=ab_620_checklist).

Focused single-topic drills (3 original interactive questions each, zero sign-up):
- [Dec 18 Planning, Workflows & Reusable Skills (50–55%)](https://nextgencertprep.com/ab-620/topics/planning-workflows/?utm_source=github&utm_medium=referral&utm_campaign=ab_620_checklist)
- [MCP vs. Foundry IQ vs. Fabric IQ & Connectors (20–25%)](https://nextgencertprep.com/ab-620/topics/mcp-foundry-fabric-iq/?utm_source=github&utm_medium=referral&utm_campaign=ab_620_checklist)
- [Solutions, Pipelines & Agent Evaluations (25–30%)](https://nextgencertprep.com/ab-620/topics/solutions-pipelines-evaluations/?utm_source=github&utm_medium=referral&utm_campaign=ab_620_checklist)
- [AB-620 Exam Format, Pass Mark & 4-Week Study Plan](https://nextgencertprep.com/ab-620/topics/exam-guide-format-study-plan/?utm_source=github&utm_medium=referral&utm_campaign=ab_620_checklist)
- [Microsoft AB-620 vs. AI-102 Comparison](https://nextgencertprep.com/ab-620/topics/ab-620-vs-ai-102/?utm_source=github&utm_medium=referral&utm_campaign=ab_620_checklist) · [Verified Official Sources](https://nextgencertprep.com/content-sources/?utm_source=github&utm_medium=referral&utm_campaign=ab_620_checklist)
- [AB-620 vs. GH-600 Exam Rules: Open-Book Learn Access, Retake & Free Annual Renewal](https://nextgencertprep.com/ab-620/topics/open-book-retake-free-renewal/?utm_source=github&utm_medium=referral&utm_campaign=ab_620_checklist) · [8-Exam Cost & Retake Planner](https://nextgencertprep.com/tools/exam-cost-retake-planner/?utm_source=github&utm_medium=referral&utm_campaign=ab_620_checklist)

---

[All checklists](../README.md) · [SY0-801](sy0-801-vs-sy0-701.md) · [MLA-C02](aws-mla-c02-blueprint.md) · [GH-600](github-gh-600-blueprint.md) · [MIT License](../LICENSE)
