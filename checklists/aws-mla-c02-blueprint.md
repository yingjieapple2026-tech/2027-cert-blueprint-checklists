# AWS Machine Learning Engineer – Associate study checklist for MLA-C02

Reviewed December 21, 2026. Check your appointment before setting a practice timer.

[Try the Bedrock exercise](../practice/mla-c02-transition-drill.md). Five matching chunks can return only three sections. Can you recover the missing evidence within the token budget?

- The [AWS booking page](https://aws.amazon.com/certification/certified-machine-learning-engineer-associate/) lists the English ME1-C02 beta at 85 questions, 170 minutes and US$75.
- The [MLA-C02 exam guide](https://docs.aws.amazon.com/aws-certification/latest/machine-learning-engineer-associate-02/machine-learning-engineer-associate-02.html) describes 50 scored and 15 unscored questions. Use your booking for the exact fee and time limit.
- [AWS announced January 14, 2027](https://aws.amazon.com/blogs/training-and-certification/september-2026-new-offerings/) as the planned general availability date. The registration page gives January 13, 2027 for all languages at the top, but its Key dates section still lists September 28, 2026 for English MLA-C01 and shows general availability as TBD. Confirm your version when scheduling.

## Which parts of MLA-C01 should I revisit?

Keep your notes on data quality, training, evaluation, deployment and monitoring. Use the [AWS task comparison](https://docs.aws.amazon.com/aws-certification/latest/machine-learning-engineer-associate-02/mla-02-comparison.html) to add the following exercises. The percentages refer to scored content. Even a domain whose weight stayed the same can have new tasks.

| Study area | MLA-C01 | MLA-C02 |
| --- | --- | --- |
| Data preparation | 28% | 28% |
| Model development | 26% | 24% |
| Deployment and orchestration | 22% | 24% |
| Operations, monitoring and security | 24% | 24% |

## 1. Prepare the data (28%)

- [ ] Split a handbook into passages. Decide which headings, dates and document identifiers should stay with each passage (1.2.7).
- [ ] Explain how embeddings support search and how you would handle sensitive fields before indexing (1.2.5 and 1.2.8).
- [ ] Check a sample of training examples for mismatched questions and answers (1.3.6).

## 2. Select and evaluate a model (24%)

- [ ] Compare two foundation models on the same task. Include output quality, response time and cost in your decision (2.1.1 and 2.1.7).
- [ ] Decide whether the problem calls for current external information or a change in model behavior. Compare retrieval, prompt changes and tuning (2.1.5 and 2.2.8).
- [ ] Measure how often the right evidence is retrieved separately from how accurately the model uses it (2.3.9 and 2.3.10).

## 3. Deploy and coordinate the workflow (24%)

- [ ] Trace a document from its source through indexing into an Amazon Bedrock knowledge base. Explain when reranking could help (3.2.7 and 3.1.8).
- [ ] Choose the tools for an agent and decide what state it must retain between steps (3.1.6 and 3.2.9).

## 4. Monitor cost, quality and safeguards (24%)

- [ ] Compare an agent tool failure with a poor model answer. Choose a signal that could reveal each problem (4.1.5 and 4.1.6).
- [ ] Estimate which costs change when the document collection doubles but the number of requests stays flat. Consider embeddings and storage as well as generated tokens (4.2.10).
- [ ] Choose safeguards for sensitive content and decide how to test their effect on useful answers (4.3.9).

## Check your reasoning

A support team replaces its handbook every Friday. The latest file exists in storage, but the search index still contains only last week's edition. Which part of the workflow should the team review first?

<details>
<summary>Show the explanation</summary>

Check the ingestion and indexing step, then verify that a known passage from the new edition can be retrieved. Reranking changes the order of available results. It cannot supply a passage missing from the index.

</details>

## Optional practice

NextGenCertPrep maintains this checklist independently of AWS. Compare [C01 and C02 study notes](https://nextgencertprep.com/mla-c02/learn/?utm_source=github&utm_medium=referral&utm_campaign=mla_c02_checklist), drill [Bedrock RAG, Recall@K & Guardrails](https://nextgencertprep.com/mla-c02/topics/bedrock-rag-evaluation/?utm_source=github&utm_medium=referral&utm_campaign=mla_c02_checklist), [SageMaker inference endpoints](https://nextgencertprep.com/mla-c02/topics/sagemaker-inference-endpoints/?utm_source=github&utm_medium=referral&utm_campaign=mla_c02_checklist), [SageMaker Pipelines & Model Monitor](https://nextgencertprep.com/mla-c02/topics/sagemaker-pipelines-model-monitor/?utm_source=github&utm_medium=referral&utm_campaign=mla_c02_checklist), check [AWS MLA-C02 fees, 50% voucher, 14-day retake & ESL +30 rules](https://nextgencertprep.com/mla-c02/topics/beta-to-ga-retake-esl-guide/?utm_source=github&utm_medium=referral&utm_campaign=mla_c02_checklist), or try [six AWS service decisions](https://nextgencertprep.com/tools/mla-c02-aws-service-picker/?utm_source=github&utm_medium=referral&utm_campaign=mla_c02_checklist). All are free without an account.

---

[All checklists](../README.md) · [SY0-801](sy0-801-vs-sy0-701.md) · [GH-600](github-gh-600-blueprint.md) · [AB-620](microsoft-ab-620-blueprint.md) · [MIT License](../LICENSE)
