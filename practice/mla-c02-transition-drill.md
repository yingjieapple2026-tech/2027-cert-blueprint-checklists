# How many passages will Bedrock return?

**AWS MLA-C01 to MLA-C02 practice · Five minutes · No AWS account required**

A maintenance planner asks, “Which replacement pump fits this machine, and does it need a new seal?” The answer requires both the fitting instructions and the replacement parts list. Your application asks Amazon Bedrock Knowledge Bases for five results. Will it receive enough evidence?

If you studied MLA-C01, keep your notes on data preparation. For MLA-C02, follow a retrieval-augmented generation (RAG) request from the way documents are split to the evidence that actually reaches the model.

## Work from this example

The knowledge base uses **hierarchical chunking** on two plain-text files. A parent chunk is a section of a file. A child chunk is a smaller piece inside that section. The search ranks child chunks. Bedrock replaces matching children with their parents and returns a shared parent only once.

For this exercise, assume a fixed ranking, enough eligible matches to fill each request, and no further filtering or reranking. The table is a constructed teaching example. The exercise supplies the child ranks so you can work through the calculation by hand.

| Rank | Child | Parent section | File | Parent tokens |
| ---: | --- | --- | --- | ---: |
| 1 | M1-a | M1 · Fitting instructions | Manual | 310 |
| 2 | M1-b | M1 · Fitting instructions | Manual | 310 |
| 3 | R1-a | R1 · Discontinued parts | Register | 280 |
| 4 | M1-c | M1 · Fitting instructions | Manual | 310 |
| 5 | M2-a | M2 · Cleaning instructions | Manual | 260 |
| 6 | R1-b | R1 · Discontinued parts | Register | 280 |
| 7 | R2-a | R2 · Replacement parts | Register | 340 |
| 8 | R3-a | R3 · Packaging | Register | 220 |

Only **M1 and R2 together** provide the required evidence. The application passes every returned parent to the model. Its text budget is 1,200 tokens after reserving space for everything else. Assume the listed token counts add exactly.

## 1. Count the returned sections

With `numberOfResults = 5`, which explanation fits the ranking?

- A. Bedrock returns two results because the matches span two files.
- B. Bedrock returns five results because every child has a unique ID.
- C. Bedrock returns three results because the matches span three parents.
- D. Bedrock returns four results because only adjacent siblings merge.

<details>
<summary>Check the count and the evidence</summary>

**C.** Write down the parent IDs for ranks 1–5. The sequence is M1, M1, R1, M1, M2. Keep each parent once. The returned text costs `310 + 280 + 260 = 850` tokens. R2 is absent, so the planner still lacks the replacement list.

- **A** counts source files. A single file can contribute several distinct parent sections.
- **B** counts child matches. With hierarchical chunking, this parameter limits how many children Bedrock retrieves.
- **D** would count M1 again at rank 4. Its parent identity stays the same even when another section intervenes.

</details>

## 2. Choose the smallest setting that works

You may change only `numberOfResults`. Which setting includes both required sections and keeps all returned text within budget?

- A. 6
- B. 7
- C. 8
- D. No setting can satisfy both constraints.

<details>
<summary>Check every option</summary>

**B.** The first child of R2 appears at rank 7. Now check what each extra rank costs.

| Option | What changes | Total tokens | Decision |
| --- | --- | ---: | --- |
| A · 6 | R1 already appeared at rank 3. | 850 | R2 is still missing. |
| B · 7 | R2 adds 340 tokens. | 1,190 | Both sections fit with 10 tokens left. |
| C · 8 | R3 adds another 220 tokens. | 1,410 | The text exceeds the budget by 210 tokens. |
| D · No setting | Rank 7 satisfies both requirements. | n/a | One feasible setting disproves this claim. |

The result count alone cannot establish that the evidence is sufficient. Check which sections arrived, then count the text you actually send. Seven works for this ranking only.

</details>

## Recheck it yourself

Cover the answer tables and change R2 from 340 to **360** tokens. Can any setting still work if the ranking stays fixed?

<details>
<summary>Reveal the one-line check</summary>

No. The first setting that includes R2 now needs `850 + 360 = 1,210` tokens. Lower settings miss R2. Higher settings cannot remove earlier parents under the stated assumptions.

</details>

If you want a second check, question 6 in the [free MLA-C02 diagnostic](https://nextgencertprep.com/mla-c02/diagnostic/?utm_source=github&utm_medium=referral&utm_campaign=mla_c02_drill) asks you to distinguish precision from recall. You can jump to it by number. No account is required.

[Return to the MLA-C02 checklist](../checklists/aws-mla-c02-blueprint.md)

## Check the AWS sources

- The [AWS comparison of MLA-C01 and MLA-C02](https://docs.aws.amazon.com/aws-certification/latest/machine-learning-engineer-associate-02/mla-02-comparison.html) lists additions **1.2.7** (preparing documents for retrieval), **3.1.8** (configuring retrieval strategies) and **3.2.7** (managing Bedrock knowledge bases).
- [How content chunking works](https://docs.aws.amazon.com/bedrock/latest/userguide/kb-chunking.html) explains the two levels under “Hierarchical chunking.”
- [Configure and customize queries](https://docs.aws.amazon.com/bedrock/latest/userguide/kb-test-config.html) explains the child limit and shared parents under “Number of source chunks.”

*NextGenCertPrep created this independent exercise with AI assistance. The scenario and numbers are fictional. AWS does not sponsor or endorse this material. Sources checked December 21, 2026.*
