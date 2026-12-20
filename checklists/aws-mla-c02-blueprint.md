# AWS Certified Machine Learning Engineer – Associate (`MLA-C02`) Blueprint Checklist

> **Exam Status:** General Availability **January 14, 2027** (replaces `MLA-C01`)  
> **Official Fee:** `$150 USD` · **Passing Score:** `720 / 1000` · **Length:** `65 questions` (50 scored + 15 unscored) · `130 minutes`  
> **Free Interactive Practice (Zero Login):** [10-Q Weighted Diagnostic](https://nextgencertprep.com/mla-c02/diagnostic/) · [MLA-C02 vs C01 Diff Guide](https://nextgencertprep.com/mla-c02/learn/) · [AWS AI/ML Service Picker](https://nextgencertprep.com/tools/mla-c02-aws-service-picker/)

---

## `MLA-C01` vs. `MLA-C02` Blueprint Shifts

Unlike legacy courses that treat Generative AI as a small appendix, **`MLA-C02` weaves Amazon Bedrock, RAG, Foundation Models (FMs), Agents, and Guardrails across all four domains**:

| Domain | Domain Name (`MLA-C02`) | `MLA-C01` | `MLA-C02` | Key Additions in `MLA-C02` |
| :--- | :--- | :---: | :---: | :--- |
| **Domain 1** | Data Preparation for ML and AI | 28% | **28%** | Unstructured RAG ingestion, fixed/semantic/hierarchical chunking, embeddings, and Bedrock Knowledge Bases sync. |
| **Domain 2** | ML Model and Foundation Model (FM) Development | 26% | **24%** | FM adaptation ladder (prompting → RAG → LoRA/fine-tuning → distillation), LLM-as-a-Judge evals, and SageMaker HyperPod. |
| **Domain 3** | Deployment and Orchestration of ML and AI Workflows | 22% | **24%** | SageMaker Inference Components, Bedrock Provisioned Throughput, Cross-Region Inference Profiles, and Bedrock Agents. |
| **Domain 4** | Operating, Monitoring, and Securing ML and AI Solutions | 24% | **24%** | Bedrock Guardrails (contextual grounding + PII redaction), prompt-attack defenses, FM invocation logging, and prompt caching. |

---

## Domain 1 · Data Preparation for ML and AI (`28%` — Highest Weight)

- [ ] **Scalable Ingestion & Storage Layouts:** Select between AWS Glue, Amazon EMR (Spark), Amazon Kinesis Data Firehose, and Amazon Managed Streaming for Apache Kafka (`MSK`); partition S3 datasets using columnar formats (`Parquet`, Apache `Iceberg`) and Pipe/Fast File Mode for large SageMaker training jobs.
- [ ] **Unstructured Document Preparation for RAG (`NEW in MLA-C02`):**
  - [ ] Compare chunking strategies: **fixed-size** (simple, fast), **semantic** (meaning-boundary preserving), and **hierarchical** (parent-child chunks for precise retrieval + rich generation context).
  - [ ] Build ingestion and incremental sync pipelines for **Amazon Bedrock Knowledge Bases** backed by Amazon OpenSearch Serverless (vector engine), Amazon Aurora PostgreSQL (`pgvector`), or Pinecone/Redis.
  - [ ] Attach metadata filters (department, effective date, security tier) to vector chunks to prevent stale or unauthorized retrieval.
- [ ] **Training-Serving Skew & Feature Engineering:**
  - [ ] Use **Amazon SageMaker Feature Store** (low-latency online store + S3 offline store with point-in-time queries) to eliminate skew between batch training and real-time inference.
  - [ ] Automate repeatable transformations in SageMaker Processing / Data Wrangler; encode categorical variables, normalize numeric features, and handle missing values consistently.
- [ ] **Data Leakage & Quality Governance:**
  - [ ] Fit scalers, imputers, tokenizers, and target encoders strictly on the **training split** (never on combined train+test data).
  - [ ] Enforce schema and distribution checks using **AWS Glue Data Quality** and Deequ; handle severe class imbalance (SMOTE, class weights, stratified splitting, threshold tuning).
- [ ] **Sensitive Data Scrubbing:** Detect and mask PII prior to training or indexing using Amazon Macie, AWS Glue Sensitive Data Detection, or Amazon Comprehend PII redaction.

> **Exam Trap:** Computing normalization mean/variance or target encodings across the full dataset before splitting introduces data leakage—always fit transformers strictly on the training fold inside an automated pipeline.

---

## Domain 2 · ML Model and Foundation Model (FM) Development (`24%`)

- [ ] **Classical ML & SageMaker Built-In Algorithms:** Match problem types to XGBoost, Linear Learner, DeepAR (forecasting), Random Cut Forest (anomaly detection), Factorization Machines, and BlazingText; tune hyperparameters with Bayesian vs. Hyperband HPO and warm pools.
- [ ] **Foundation Model Adaptation Ladder (`NEW in MLA-C02`):**
  - [ ] Start with lowest complexity and cost: **Prompt Engineering / Few-Shot** → **RAG (Bedrock Knowledge Bases)** → **Parameter-Efficient Fine-Tuning (`LoRA`/PEFT)** → **Continued Pre-Training**.
  - [ ] Know when **RAG beats Fine-Tuning:** dynamic or frequently changing proprietary facts (inventory, pricing, policies) require RAG for fresh grounding and citations; fine-tuning adapts output style, strict schema formatting, or domain reasoning patterns.
- [ ] **Model Compression & Distillation (`NEW in MLA-C02`):** Apply **Amazon Bedrock Model Distillation** (transferring capability from a large teacher FM to a smaller, faster student FM), quantization (`INT8`/`FP8`), pruning, and SageMaker Neo compilation to lower latency and inference cost.
- [ ] **Distributed Training & Resiliency:** Choose Data Parallelism (large dataset, model fits on 1 GPU) vs. Model/Tensor/Pipeline Parallelism (model exceeds single-GPU VRAM); use **Managed Spot Training** with S3 checkpointing for cost savings and **Amazon SageMaker HyperPod** for self-healing multi-node LLM clusters.
- [ ] **Classical & Generative AI Evaluation:**
  - [ ] Select classical metrics accurately: **PR-AUC** (over ROC-AUC) for heavily imbalanced fraud/anomaly tasks, F1/Precision/Recall trade-offs, RMSE vs. MAE, and calibration curves.
  - [ ] Evaluate FMs and RAG pipelines using **faithfulness / groundedness**, context precision/recall, toxicity, latency (`TTFT` / tokens per second), cost per 1k tokens, **Bedrock Model Evaluation**, and calibrated **LLM-as-a-Judge** or Automated Reasoning checks.

> **Exam Trap:** Fine-tuning an LLM does **not** reliably solve rapidly changing knowledge or eliminate hallucinations on private daily records—use Amazon Bedrock Knowledge Bases (RAG) with contextual grounding checks instead.

---

## Domain 3 · Deployment and Orchestration of ML and AI Workflows (`24%`)

- [ ] **SageMaker Inference Option Matrix:**
  - [ ] **Real-Time Inference:** Persistent endpoints for strict sub-second latency, GPU acceleration, and predictable traffic.
  - [ ] **Serverless Inference:** Auto-scales to zero for sporadic/intermittent traffic that tolerates cold starts (CPU-based, smaller payloads).
  - [ ] **Asynchronous Inference:** Queued execution for large payloads (**up to 1 GB**) and long processing times (up to 1 hour) with auto-scaling to zero.
  - [ ] **Batch Transform:** Offline scoring over large S3 datasets with no persistent endpoint needed.
- [ ] **GPU Bin-Packing & Multi-Model Serving (`NEW in MLA-C02`):**
  - [ ] Use **SageMaker Multi-Model Endpoints (`MME`)** for hundreds of homogeneous models sharing one container framework.
  - [ ] Use **SageMaker Inference Components** when packing **heterogeneous containers or multiple LLMs/adapters** with distinct GPU/CPU/RAM allocations onto shared instances with per-component autoscaling.
- [ ] **Amazon Bedrock Serving & Throughput Tiers (`NEW in MLA-C02`):**
  - [ ] Compare **On-Demand** (pay-per-token) vs. **Provisioned Throughput** (reserved model units for guaranteed high throughput / required for custom fine-tuned FMs) vs. **Cross-Region Inference Profiles** (automatic multi-region failover and higher burst throughput across AWS regions).
  - [ ] Use **Bedrock Batch Inference** for asynchronous offline FM processing at roughly 50% lower token cost than On-Demand.
- [ ] **Agentic & Workflow Orchestration:** Build multi-step **Amazon Bedrock Agents** with OpenAPI action-group Lambda functions, session attributes, and deterministic **AWS Step Functions** orchestration with exponential backoff and idempotent retries.
- [ ] **CI/CD & Production Release Patterns:** Automate builds via **SageMaker Pipelines**, **Model Registry** (Pending → Approved → Cross-Account deploy), EventBridge triggers, and **Blue/Green Canary or Linear** deployments with CloudWatch automatic rollback alarms and Shadow Variant testing.

> **Exam Trap:** `SageMaker Multi-Model Endpoints (MME)` require a single shared container; to host heterogeneous containers or independently scaled LLMs on a shared GPU fleet, choose **`SageMaker Inference Components`**.

---

## Domain 4 · Operating, Monitoring, and Securing ML and AI Solutions (`24%`)

- [ ] **SageMaker Model Monitor & Drift Automation:** Enable Data Capture on endpoints and schedule **Data Quality**, **Model Quality** (ground-truth join), **Bias Drift** (Clarify), and **Feature Attribution Drift** monitors; route CloudWatch alarm breaches to EventBridge to trigger automated SageMaker retraining pipelines.
- [ ] **Amazon Bedrock Guardrails (`NEW in MLA-C02`):**
  - [ ] Enforce **Content Filters**, **Denied Topics**, **Word Filters**, **Sensitive Information / PII Redaction & Masking**, and **Prompt-Attack Filtering**.
  - [ ] Enable **Contextual Grounding Checks** (grounding score + relevance score) to block hallucinated responses that stray from retrieved RAG source passages.
- [ ] **Network, Encryption & IAM Isolation:**
  - [ ] Run SageMaker Studio, training jobs, and endpoints inside private VPC subnets with `EnableNetworkIsolation` where required and **Interface VPC Endpoints (AWS PrivateLink)** for S3, ECR, KMS, SageMaker Runtime, and Bedrock Runtime.
  - [ ] Encrypt S3 buckets, EBS volumes, Feature Store, and inter-container traffic with **AWS KMS Customer-Managed Keys (CMKs)** and least-privilege IAM execution roles.
- [ ] **Safe Observability & Logging:** Configure CloudTrail, CloudWatch Logs/Metrics, and **Bedrock Model Invocation Logging**—always pair invocation logging with PII redaction/Guardrails, KMS-encrypted S3 log buckets, and strict IAM policies so regulated user prompts are never leaked in plaintext logs.
- [ ] **Cost & Latency Optimization:** Enable **Bedrock Prompt Caching** for long repeated system prompts/documents, use Batch Inference for offline FM jobs, right-size GPU instances with Inference Recommender, configure auto-scaling cooldown periods to prevent thrashing, and leverage Spot Training with checkpoints.

> **Exam Trap:** Turning on `Bedrock Model Invocation Logging` straight to an unredacted S3 bucket can expose regulated customer PII—combine Bedrock Guardrails PII anonymization with KMS encryption and tight S3 bucket policies.

---

## AWS Service Selection Quick Reference

| Scenario Signal | Optimal AWS Choice |
| :--- | :--- |
| Intermittent traffic, small payloads, cold start OK, zero idle cost | **SageMaker Serverless Inference** |
| 500 MB medical/video payload, 10-minute inference time | **SageMaker Asynchronous Inference** |
| Packing multiple LLMs with different containers/GPUs on shared hosts | **SageMaker Inference Components** |
| Dynamic private company policies need grounded answers + citations | **Amazon Bedrock Knowledge Bases (RAG)** |
| Block hallucinations unsupported by retrieved RAG context | **Amazon Bedrock Guardrails (Contextual Grounding)** |
| High-burst FM traffic needing automatic multi-region quota resilience | **Bedrock Cross-Region Inference Profiles** |
| Offline nightly summarization of 2M support tickets at lowest FM cost | **Amazon Bedrock Batch Inference** |
| Resilient 64-node distributed LLM pre-training with hardware auto-recovery | **Amazon SageMaker HyperPod** |

---

## Free Companion Drills (Zero Login)

- **Test your `MLA-C02` readiness on the `100–1000` scale:** [Free 10-Q MLA-C02 Diagnostic](https://nextgencertprep.com/mla-c02/diagnostic/)
- **Drill AWS service selection trade-offs:** [MLA-C02 AWS AI/ML Service Picker](https://nextgencertprep.com/tools/mla-c02-aws-service-picker/)
- **Review full `MLA-C02 vs MLA-C01` study guide:** [MLA-C02 Blueprint & Change Guide](https://nextgencertprep.com/mla-c02/learn/)
- **Practice under exam conditions:** [MLA-C02 Timed Mock Exam](https://nextgencertprep.com/mla-c02/mock-exam/)

---

*Independent study checklist compiled from publicly available exam objectives. Not affiliated with or endorsed by Amazon Web Services (AWS). Never use or share leaked exam questions.*
