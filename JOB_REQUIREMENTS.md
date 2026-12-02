# Job Requirements — AI Infrastructure Engineer

**Role:** AI Infrastructure Engineer (level 20, mid-level)
**Cycle:** 2026-12
**Postings analyzed:** 31 (last 90 days, window starting 2026-09-03)
**Owning learning track:** [`ai-infra-engineer-learning`](./)

This document maps requirements sampled from current job postings onto the existing curriculum. Machine-readable form is in [`.aicg/job-requirements.json`](./.aicg/job-requirements.json). Proposed additions (if any) live in [`.aicg/curriculum-plan-delta.json`](./.aicg/curriculum-plan-delta.json).

Ownership rule: each requirement is assigned to the lowest-level role where it is genuinely required. Higher-level tracks reference the owner unless they need different depth.

---

## Summary

Of 31 distinct requirements extracted, **25 are fully covered** by existing modules/exercises, **5 are partially covered** (deep ownership at senior/junior tracks per the ownership rule), and **1 uncovered item is far below the 0.30 frequency threshold** (MCP at 0.03). Per the continuity-bias policy, **no additions are proposed this cycle** — the fifth consecutive cycle to reach this conclusion (2026-08, 2026-09, 2026-10, 2026-11, 2026-12).

**The 2026-11 cycle set three concrete triggers for 2026-12. All three failed mechanically:**

- **Dynamo ≥10 postings OR disaggregated serving ≥0.30:** observed Dynamo 3/31 (Prime Intellect p10, Lyceum p11, Baseten Platform p19 — first time the 3-posting evidence floor clears) and disaggregated-serving 3/31 = 0.10; union = 5/31 = 0.16. Neither sub-trigger fires. **Not fired.**
- **OTel GenAI semantic conventions named at ≥0.30:** observed 1/31 (Grafana Labs p20 — first explicit mention in posting language, but vendor-side; Grafana is hiring the OTel SDK author, not a consumer). **Not fired.**
- **Bare-metal networking escalation (level-balanced n≥25 with hard-requirement rate ≥0.30):** observed level-balanced n=18 (below the n≥25 size bar) with hard-only rate 3/18 = 0.167 (below 0.30). **Not fired on either criterion.**

Signal stability vs 2026-11:

- **Bare-metal networking** dipped slightly to **0.35** (was 0.42, 0.40, 0.43) — still above threshold, fourth consecutive cycle above 0.30. Level-balanced view (mid + mid-senior, n=18) is 0.389 overall; hard-only is 0.167. Hard-requirement DEPTH remains concentrated at senior/staff postings (Groq Staff Networking p02 — leaf-spine fabrics, VLANs/VRFs/EVPN/VXLAN, NVL72, Spectrum-X as hard; Anduril Physical Infra p22 — NVLink/InfiniBand/RoCE/Spectrum-X in hundreds-of-GPU clusters as hard; Microsoft Pre-Training Infra p24 — InfiniBand/NVLink in required qualifications; CoreWeave AIObs p14 — NVLink/InfiniBand/RoCE fabric behavior as hard). Senior-track ownership stays appropriate.
- **Go/Rust/C++ systems programming** held at **0.68** (was 0.64, 0.69, 0.66). Ownership per the rule remains with the junior track (`ai-infra-junior-engineer-learning`). mod-101 already notes multi-language exposure. No engineer-track action warranted.
- **Kubernetes** stable at **0.74** (was 0.70, 0.54, 0.77). Fully covered by mod-104.
- **LLM serving frameworks** rebounded to **0.35** (was 0.18, 0.40, 0.34) — inference/physical-infra heavy slice this cycle. Fully covered by mod-110 exercise-03 (vLLM deep-dive), exercise-01 (production LLM serving), and exercise-06 (inference optimization).
- **GPU/CUDA stack** rebounded to **0.52** (was 0.39, 0.63) — sampling composition. Fully covered by mod-107.
- **Observability** uptick to **0.29** (was 0.18, 0.34, 0.46) — just below the 0.30 continuity threshold.

Watch-list items with **material movement** vs 2026-11:

- **NVIDIA Dynamo:** 3/31 (Prime Intellect, Lyceum, Baseten Platform) — up from 1/33, 2/35, 1/33. **First time the 3-posting evidence floor clears for Dynamo specifically.** Three distinct non-NVIDIA employers at mid-to-senior level, including one that puts "Dynamo" in the job title (Lyceum). Overall rate 0.10 is still well below the 0.30 continuity threshold and the >=10 posting trigger. See [watch-list](#nvidia-dynamo--first-time-crossing-the-3-posting-evidence-floor).
- **Disaggregated serving:** 3/31 (Fireworks p05, Baseten Inference Perf p06, Prime Intellect p10). Flat vs last cycle (3/33 = 0.09) at 0.10. Conceptual substrate (prefill/decode, KV-cache management) already covered in mod-110 exercise-03.
- **OTel GenAI conventions:** 1/31 (Grafana Labs p20 — Staff Python-OTel-SDK engineer specifically building `gen_ai.*` instrumentation). First explicit posting-side mention. Vendor-side — the SDK author, not a consumer. Still below the 3-posting evidence floor.
- **MCP:** 1/31 (ServiceNow p29 — "A2A and MCP protocols" in team description). Fifth consecutive cycle in the 0.03-0.06 band.
- **Kubernetes DRA:** 0/31 (was 1/33 at NVIDIA last cycle — vendor-side only). Regressed.

The 2026-10 "infra engineers build LLM agents for ops" signal uptick back to **0.10** (was 0.06, 0.11, 0.23) — ServiceNow AI-Native DevOps p29 is explicit ("Confident use of AI coding assistants ... deploy, operate, and troubleshoot AI-powered services in production ... A2A and MCP protocols"), Salesforce p30 names multi-agent-framework developer tooling, Groq p03 names AI coding-assistant use as bonus. Still below threshold, but this is enterprise-SaaS product strategy rather than a shift in the generalist AI Infra Engineer market.

---

## Requirements by Category

### Programming Foundations

| Requirement | Frequency | Owner | Coverage |
|---|---|---|---|
| Python for infrastructure automation | 0.78 | [Junior AI Infra Engineer](../ai-infra-junior-engineer-learning/) | [`mod-101-foundations`](./lessons/mod-101-foundations/) |
| Systems programming in Go / Rust / C++ | 0.68 | [Junior AI Infra Engineer](../ai-infra-junior-engineer-learning/) — see [note](#note-on-gorustcpp) | [`mod-101-foundations`](./lessons/mod-101-foundations/) — partial |

**Evidence highlights:** Together AI AI Infra Systems (p01): *"Strong software engineering skills in Python, Go, or Rust"*. Groq Networking (p02): *"built Kubernetes controllers, operators, and custom resources in Go"*. xAI (p04): *"Experience with Python and compiled languages such as C++ or Rust"*. Fireworks (p05): *"Strong programming skills in Python, Go, or a similar language"*. Baseten Inference Performance (p06): *"one or more general-purpose programming languages, such as Python or C++"*. Cohere GPU Infra (p07): *"Written software in Python or Go"*. Cohere MLOps (p09): *"Experience writing Python or Go and contributing to open-source projects"*. Prime Intellect (p10): *"Rust, C++"* under Systems Performance Languages (nice-to-have). Lyceum (p11): *"Strong proficiency in Go and Python"*. CoreWeave Senior Inf (p13): *"Strong coding in Python or Go (C++ a plus)"*. Lambda (p15): *"Go and/or Python"*. Modal Machines (p17) names bare-metal provisioning control planes; Go nice-to-have. Microsoft Pre-Training (p24): *"C, C++, C#, Java, JavaScript, or Python"*. Mastercard p27: *"polyglot microservice environments (Rust, Go, Java/Flink, C++)"*. ServiceNow (p29): *"Go, Python, or similar languages"*. Palantir (p28): *"Java, C++, Python, Rust"*.

<a id="note-on-gorustcpp"></a>**Note on Go/Rust/C++:** Fifth consecutive cycle in the 0.64-0.69 band (0.68 this cycle). Per the ownership rule, language-breadth sits at the junior track. mod-101 already notes multi-language exposure. The junior-track cycle (`ai-infra-junior-engineer-learning`) should evaluate whether a dedicated Go or Rust exercise is warranted there; not an engineer-level action.

### Containers & Orchestration

| Requirement | Frequency | Owner | Coverage |
|---|---|---|---|
| Docker, multi-stage builds, GPU containers | 0.16 (explicit) | This role | [`mod-103-containerization`](./lessons/mod-103-containerization/) |
| Production Kubernetes (CRDs, operators, GPU scheduling, RBAC) | 0.74 | This role | [`mod-104-kubernetes`](./lessons/mod-104-kubernetes/) |

**Evidence highlights:** Groq Networking (p02): *"Strong Kubernetes and Linux networking experience; Practical knowledge of CNI behavior, Cilium or comparable systems, network policy, service exposure"*. Groq K8s Platform (p03): *"Experience building or operating Kubernetes-based systems, including areas such as controllers/operators, CRDs, cluster lifecycle, node management, scheduling, networking, or platform services"*. Cohere GPU Infra (p07): *"Run GPU Kubernetes clusters with thousands of GPUs for ML or HPC workloads ... Deploy and operate GPU Kubernetes clusters across clouds"*. vCluster (p21): *"5+ years of experience deploying and operating Kubernetes in production ... CNI plugins, overlay networks, load balancing, and connectivity diagnosis"*. Mastercard (p27): *"Deep Kubernetes expertise, including node groups, OIDC, Pod Identity or IRSA, cluster autoscaling, and EKS upgrades"*; *"ECR image registry management, image scanning, multi-stage Dockerfile practices, non-root container enforcement"*. Abridge (p31): *"Expertise in Kubernetes administration, including custom resource definitions, operators, and cluster management"*. Docker continues as a baseline-assumption; most explicit mentions now surface inside the K8s bullet.

### Cloud Platforms

| Requirement | Frequency | Owner | Coverage |
|---|---|---|---|
| Deep AWS/GCP/Azure + working knowledge of a second | 0.29 (explicit) | This role | [`mod-102-cloud-computing`](./lessons/mod-102-cloud-computing/) |
| Multi-cloud + hybrid on-prem/cloud/edge patterns | 0.13 | This role | [`mod-102-cloud-computing`](./lessons/mod-102-cloud-computing/) + [`mod-109-infrastructure-as-code`](./lessons/mod-109-infrastructure-as-code/) |

**Evidence highlights:** xAI (p04): *"GPU compute infrastructure, training frameworks, and experimentation tools"* — cross-cloud implicit. Cohere GPU (p07): *"Deploy and operate GPU Kubernetes clusters across clouds, and bring up new hardware generations"*. Prime Intellect (p10): *"AWS/GCP service experience, cloud deployment patterns"*. Lambda Cloud Foundations (p15): *"Deep experience managing AWS at scale: multi-account organizations, IAM and permission boundaries, SCPs, and resource organization ... Hands-on experience with Azure, GCP, or OCI alongside AWS"*. Microsoft Principal (p25): *"5+ years of experience running distributed services on public cloud platforms such as Microsoft Azure, Amazon Web Services (AWS), or Google Cloud Platform (GCP)"*. Mastercard (p27): *"Own and operate AWS EKS platforms; Build AWS CDK infrastructure"*. ServiceNow (p29): *"Architect and optimize cloud infrastructure across public and private cloud environments"*. Hybrid-cloud signals remain concentrated at enterprise/finance employers (Mastercard, Microsoft, ServiceNow).

### Infrastructure as Code & CI/CD

| Requirement | Frequency | Owner | Coverage |
|---|---|---|---|
| Terraform (or equivalent IaC — Pulumi, Ansible, AWS CDK), Helm | 0.29 | This role | [`mod-109-infrastructure-as-code`](./lessons/mod-109-infrastructure-as-code/) |
| CI/CD (GitHub Actions / GitLab / Jenkins); GitOps (ArgoCD/Flux) | 0.26 | This role | [`mod-109-infrastructure-as-code`](./lessons/mod-109-infrastructure-as-code/) + [`mod-106-mlops`](./lessons/mod-106-mlops/) |
| Secrets management, IAM, SSO/OIDC, API security | 0.16 | This role | [`mod-109-infrastructure-as-code`](./lessons/mod-109-infrastructure-as-code/) |

**Evidence highlights:** Together AI (p01): *"Experience with Linux, Kubernetes, Terraform, Ansible, or similar infrastructure technologies"*. Prime Intellect (p10): *"Terraform/Ansible, infrastructure-as-code"*. Lambda (p15): *"Strong foundation in infrastructure-as-code (Terraform) and the tooling around it: modules, state management, and automated plan/apply workflows ... Own and evolve the IaC execution platform (Terraform, Atlantis)"*. Anduril (p22): *"Strong automation background. You build repeatable, automated deployment pipelines"*. Shield AI (p23): *"Experience packaging and deploying cloud-native infrastructure using Terraform and Helm"*. Mastercard (p27): *"AWS CDK infrastructure (TypeScript preferred) ... CI/CD and GitOps experience with Jenkins, Bitbucket or GitHub workflows, ArgoCD or Flux, feature branches"*. ServiceNow (p29): *"Design and implement infrastructure automation using Infrastructure as Code (IaC) and Kubernetes-native tooling, including Terraform, Ansible, Helm, and Kubernetes Operators ... Build and maintain CI/CD pipelines and GitOps workflows using tools such as Jenkins, GitHub Actions, Tekton, and ArgoCD"*. Groq K8s (p03): *"Kubernetes-native controllers, fabric-manager APIs, and GitOps; declarative configuration and continuous reconciliation"*. AWS CDK appears for the first time (Mastercard p27) but is a single-posting signal; mod-109 Terraform coverage transfers directly.

### Observability & Reliability

| Requirement | Frequency | Owner | Coverage |
|---|---|---|---|
| Metrics/logs/traces (Prometheus, Grafana, OTel, Datadog) with SLOs | 0.29 | This role | [`mod-108-monitoring-observability`](./lessons/mod-108-monitoring-observability/) |
| On-call rotations, incident response, RCA | 0.16 | This role | [`mod-108-monitoring-observability`](./lessons/mod-108-monitoring-observability/) |
| OpenTelemetry GenAI semantic conventions (`gen_ai.*`) | **0.03** | This role | See [watch-list](#opentelemetry-genai-semantic-conventions--first-explicit-mention-but-vendor-side) |

**Evidence highlights:** Prime Intellect (p10): *"Build metrics, logs, tracing; structured incident response and SLO management"*. Lyceum (p11): *"Familiarity with observability tooling (Prometheus, Grafana, OpenTelemetry, or similar)"*. CoreWeave AIObs (p14): *"observability stacks (Prometheus, Grafana, OpenTelemetry) used to monitor and diagnose infrastructure"*. Modal (p17): *"Monitor network health and reliability across many datacenters, and standardize bare-metal network configuration"*. Baseten Platform (p19): *"Instrument deep observability (metrics, traces, logs)"*. Grafana Labs (p20): *"Core stack is Python and OpenTelemetry; advance the Python OpenTelemetry SDK for Generative AI"*. Anduril (p22): *"Familiarity with GPU/network observability tooling (DCGM, fabric telemetry) and automated fault detection"*. Mastercard (p27): *"CloudWatch Container Insights, AWS Distro for OpenTelemetry (ADOT), Prometheus, Grafana, and distributed tracing on EKS"*. **OTel GenAI semantic conventions named in 1 posting (Grafana Labs p20) — first-mover vendor-side signal, see watch-list.**

### GPU Computing & Distributed Training

| Requirement | Frequency | Owner | Coverage |
|---|---|---|---|
| NVIDIA GPU stack (CUDA, GPU Operator, MIG, GPU node ops) | 0.52 | This role | [`mod-107-gpu-computing`](./lessons/mod-107-gpu-computing/) |
| Distributed training (PyTorch DDP, FSDP, DeepSpeed, Ray Train, Megatron/JAX) | 0.19 | This role | [`mod-107-gpu-computing/exercises/exercise-06-distributed-gpu-training`](./lessons/mod-107-gpu-computing/exercises/exercise-06-distributed-gpu-training/) |
| **Bare-metal networking (InfiniBand, NCCL, NVLink, RoCE)** | **0.35 (fourth cycle above threshold)** | [Senior AI Infra Engineer](../ai-infra-senior-engineer-learning/) | Partial — [`mod-107`](./lessons/mod-107-gpu-computing/) covers exposure; deep ops belong at senior/performance track |
| High-performance parallel storage (VAST, Weka, Lustre, DDN, GPUDirect Storage) | 0.13 | [Senior AI Infra Engineer](../ai-infra-senior-engineer-learning/) | Not directly covered; concept exposure via [`mod-107`](./lessons/mod-107-gpu-computing/) |
| Bare-metal server provisioning (PXE/iPXE, BMC/IPMI/Redfish, firmware) | 0.10 | [Senior AI Infra Engineer](../ai-infra-senior-engineer-learning/) | Partial via [`mod-107`](./lessons/mod-107-gpu-computing/) |
| GPU scheduling (NVIDIA GPU Operator, Run:AI/KAI, Volcano, **DRA**) | 0.16 | This role | [`mod-104-kubernetes`](./lessons/mod-104-kubernetes/) |

**Evidence highlights:** xAI (p04): *"Low-level understanding of compute systems, including distributed storage, NVIDIA drivers, CUDA toolkits, and networking"*. Baseten Inference Performance (p06): *"Deep understanding of GPU architecture"*. Cohere GPU Infra (p07): *"Run GPU Kubernetes clusters with thousands of GPUs ... Familiarity with RDMA, NCCL, or accelerator health is a plus ... Automate node, GPU, and fabric fault detection and remediation"*. Prime Intellect (p10): *"Full-Stack Debugging: Comfortable debugging CUDA/NCCL, drivers/kernels ... GPU-aware bin-packing and scheduling across heterogeneous fleets; InfiniBand"*. CoreWeave Senior Inf (p13): *"Experience with CUDA kernels, NCCL/SHARP, RDMA/NUMA, or GPU interconnect"*. CoreWeave AIObs (p14): *"GPU utilization and efficiency, interconnect (NVLink, InfiniBand, RoCE) fabric behavior"*. Modal (p17): *"Experience with GPUs and the NVIDIA software stack in production (drivers, health monitoring, XIDs, RDMA/NVLink) ... You've operated fleets of physical hardware (bare-metal provisioning, BMC/IPMI, PXE or network boot, firmware)"*. vCluster (p21): *"Configure and troubleshoot GPU nodes (GPU Operator, CUDA, RDMA/InfiniBand), CNI and storage ... Ceph, Rook, Weka, Longhorn"*. Anduril Physical Infra (p22): *"10+ years in a hands on infrastructure, HPC, or datacenter engineering role supporting GPU compute at scale ... H200/B200/B300 ... cabling, firmware/driver management ... NVLink, InfiniBand, RoCE, Spectrum-X in clusters of hundreds of GPUs ... Network fabric tuning (congestion control, adaptive routing, QoS) ... VAST, DDN, Weka, Lustre ... NVIDIA NVL72 rack scale systems ... Run:ai or similar GPU scheduling/orchestration experience strongly preferred"*. Microsoft Pre-Training (p24): *"Optimize collective communication libraries (e.g., NCCL) for emerging NVLink and InfiniBand topologies ... Experience in networking (InfiniBand, NVLink), storage systems, or distributed training parallelisms"*. Cohere Training (p08): *"Distributed training; Large-scale model training ... JAX; PyTorch; XLA; MLIR ... Kubernetes; Slurm; Ray"*. Shield AI (p23): *"PyTorch, Hugging Face Transformers, distributed training techniques"*.

### LLM Serving & Inference Optimization

| Requirement | Frequency | Owner | Coverage |
|---|---|---|---|
| LLM serving frameworks (vLLM, SGLang, TensorRT-LLM, Triton, TGI, **Dynamo**); continuous batching, PagedAttention, KV-cache, token streaming, rate limiting | 0.35 | This role | [`mod-110-llm-infrastructure/exercises/exercise-03-vllm-deep-dive`](./lessons/mod-110-llm-infrastructure/exercises/exercise-03-vllm-deep-dive/) + [`exercise-01-production-llm-serving`](./lessons/mod-110-llm-infrastructure/exercises/exercise-01-production-llm-serving/) + [`exercise-06-inference-optimization-llm`](./lessons/mod-110-llm-infrastructure/exercises/exercise-06-inference-optimization-llm/) |
| NVIDIA-specific serving (Triton, Dynamo, NeMo, TensorRT) | 0.26 | This role | [`exercise-06-inference-optimization-llm`](./lessons/mod-110-llm-infrastructure/exercises/exercise-06-inference-optimization-llm/) + [`exercise-01-production-llm-serving`](./lessons/mod-110-llm-infrastructure/exercises/exercise-01-production-llm-serving/) |
| Model quantization (INT8/INT4/FP8/FP4/FP6, GPTQ, AWQ) | 0.10 | This role | [`exercise-06-inference-optimization-llm`](./lessons/mod-110-llm-infrastructure/exercises/exercise-06-inference-optimization-llm/) + [`mod-107/exercise-08-mixed-precision`](./lessons/mod-107-gpu-computing/exercises/exercise-08-mixed-precision/) |
| Advanced inference (speculative decoding, KV-cache tuning, prefix caching, Eagle, multi-LoRA, disaggregated serving) | 0.19 | This role | [`exercise-03-vllm-deep-dive`](./lessons/mod-110-llm-infrastructure/exercises/exercise-03-vllm-deep-dive/) + [`exercise-13-semantic-caching`](./lessons/mod-110-llm-infrastructure/exercises/exercise-13-semantic-caching/) |
| **NVIDIA Dynamo + NIXL** (disaggregated inference) | **0.10** | This role | [`exercise-03-vllm-deep-dive`](./lessons/mod-110-llm-infrastructure/exercises/exercise-03-vllm-deep-dive/) — conceptual substrate covered; see [watch-list](#nvidia-dynamo--first-time-crossing-the-3-posting-evidence-floor) |

**Evidence highlights:** Fireworks (p05): *"Basic understanding of LLM knowledge (e.g., context length, disaggregated prefill, KV cache memory estimation, etc) ... Experience with open source inference engine like vLLM, Sglang, or TRT-LLM"*. Baseten Inference Perf (p06): *"Contribute upstream to open-source inference engines (vLLM, SGLang, TensorRT-LLM) ... quantization, speculative decoding, continuous batching ... quantization (FP8/FP4, AWQ, GPTQ) or speculative decoding in production ... profile and optimize inference end to end, from kernel launch overhead and memory layout up to request scheduling, prefill/decode disaggregation, and cache-aware routing"*. Prime Intellect (p10): *"Hands-on with at least one of vLLM, SGLang, TensorRT-LLM ... apply techniques such as quantization and speculative decoding ... familiarity with distributed and disaggregated serving infrastructure such as NVIDIA Dynamo"*. Lyceum (p11): *"Experience with NVIDIA Dynamo or similar inference orchestration/routing frameworks ... GPU serving infrastructure (vLLM, Triton, TensorRT-LLM)"* (core stack: "Go, Python, Kubernetes, NVIDIA Dynamo, vLLM/Triton, Prometheus/Grafana"). CoreWeave Entry-level Inf (p12): *"Implement features in Python/Go/C++ for model-serving services (e.g., Triton, vLLM, TensorRT-LLM, Ray Serve)"*. CoreWeave Senior Inf (p13): *"Contributions to inference frameworks (vLLM, Triton, TensorRT-LLM, Ray Serve) ... batching, caching, mixed precision (BF16/FP8)"*. Nebius (p16): *"Deploy and benchmark open-weight models with serving stacks such as vLLM or SGLang"*. Databricks Model Serving (p18): *"model serving, inference systems, or related infrastructure ... High-throughput, low-latency inference across CPU and GPU workloads ... routing, caching, observability, and intelligent autoscaling across serving infrastructure"*. Baseten Platform (p19): *"Experience with vLLM, SGLang, TensorRT-LLM, TGI, or Dynamo ... 2x faster inference with KV cache-aware routing ... multi-cloud capacity management (MCM)"*. Goldman Sachs (p26): *"Experience building containerized runtime environments for model serving (e.g. vLLM, SGLang, TensorRT, Triton, AWS Multi Model Server)"*. Abridge (p31): *"Expertise with model serving frameworks such as NVIDIA Triton Server, VLLM, TRT-LLM"*.

### LLM Security, Guardrails, & Cost

| Requirement | Frequency | Owner | Coverage |
|---|---|---|---|
| LLM safety controls: guardrails, prompt-injection defense, PII redaction, tool-use security | 0.00 | This role | [`exercise-11-llm-guardrails`](./lessons/mod-110-llm-infrastructure/exercises/exercise-11-llm-guardrails/) |
| LLM cost routing/attribution, semantic caching, GPU utilization | 0.06 | This role | [`exercise-08-llm-cost-routing`](./lessons/mod-110-llm-infrastructure/exercises/exercise-08-llm-cost-routing/) + [`exercise-13-semantic-caching`](./lessons/mod-110-llm-infrastructure/exercises/exercise-13-semantic-caching/) + [`mod-107/exercise-11-gpu-cost-optimization`](./lessons/mod-107-gpu-computing/exercises/exercise-11-gpu-cost-optimization/) |

**Evidence highlights:** Databricks (p18) names *"routing, caching, observability, and intelligent autoscaling across serving infrastructure"*. Baseten Platform (p19) names *"2x faster inference with KV cache-aware routing"* and *"multi-cloud capacity management (MCM)"*. Zero explicit guardrails mentions this cycle (was 0.03 at Capital One last cycle — sampling composition). Existing coverage holds.

### MLOps, Data Pipelines & Model Registry

| Requirement | Frequency | Owner | Coverage |
|---|---|---|---|
| Model registry, experiment tracking, feature stores (MLflow, Feast/Tecton, Argo Workflows) | 0.03 | This role | [`mod-106-mlops`](./lessons/mod-106-mlops/) |
| Data pipelines (Airflow/Prefect/Dagster/Argo, Spark, Kafka) | 0.00 | This role | [`mod-105-data-pipelines`](./lessons/mod-105-data-pipelines/) |
| Fine-tuning pipelines (LoRA, SFT, DPO, RLHF, GRPO) | 0.00 | This role | [`exercise-05-finetuning-at-scale`](./lessons/mod-110-llm-infrastructure/exercises/exercise-05-finetuning-at-scale/) |

**Evidence highlights:** Fireworks (p05): *"PyTorch, MLflow, Vertex AI, SageMaker, Kubernetes"*. Zero explicit data-pipelines / fine-tuning mentions this cycle — the inference/physical-infra heavy slice did not include dedicated data-platform or post-training employers. Existing coverage holds.

---

## Requirements below threshold (watch-list, not proposed)

### NVIDIA Dynamo — first time crossing the 3-posting evidence floor

- **Frequency this cycle:** 0.10 (3/31). **Trajectory: 1/33 (2026-10) -> 2/35 (also 2026-10 counting NIXL) -> 1/33 (2026-11) -> 3/31 (2026-12).** This is the first cycle where Dynamo clears the 3-posting evidence floor at engineer-adjacent employers.
- **Who named it:** (1) **Prime Intellect** (p10, MoTS Inference, mid-senior): *"familiarity with distributed and disaggregated serving infrastructure such as NVIDIA Dynamo"* — nice-to-have. (2) **Lyceum Technology** (p11, MoTS Infra k8s Dynamo, mid, Zurich): *"Experience with NVIDIA Dynamo or similar inference orchestration/routing frameworks"* — nice-to-have. Dynamo is also in the job title and listed in the core stack ("Go, Python, Kubernetes, NVIDIA Dynamo, vLLM/Triton, Prometheus/Grafana"). (3) **Baseten** (p19, Inference Platform, mid-senior): *"Experience with vLLM, SGLang, TensorRT-LLM, TGI, or Dynamo"* — bonus.
- **Trigger status:** The 2026-11 cycle set a trigger: *"If 2026-12 shows Dynamo in ≥10 postings OR disaggregated serving ≥0.30, propose an exercise addition to mod-110."* Observed: Dynamo 3/31 (0.10), disaggregated 3/31 (0.10), union 5/31 (0.16). **Mechanically below both sub-triggers. NOT FIRED.**
- **Context:** Dynamo has now diffused beyond NVIDIA itself. Three independent, non-NVIDIA employers at mid-to-senior IC level name it explicitly, including one (Lyceum) that puts "Dynamo" in the role title. This is a material inflection vs prior cycles but the overall frequency 0.10 remains far below the 0.30 continuity threshold. The underlying concepts (continuous batching, KV-cache management, prefill/decode separation) are already covered in [`exercise-03-vllm-deep-dive`](./lessons/mod-110-llm-infrastructure/exercises/exercise-03-vllm-deep-dive/) and [`exercise-06-inference-optimization-llm`](./lessons/mod-110-llm-infrastructure/exercises/exercise-06-inference-optimization-llm/); Dynamo is a peer serving framework that reuses the same substrate.
- **Decision:** Watch-list. Re-measure 2027-01 with a sample composition that doesn't lean as heavily toward inference specialists. If Dynamo stays in the 3-5 postings range AT engineer-adjacent (mid/mid-senior) level, that's structural diffusion; if it climbs to 5-10+ postings, the trigger at ≥10 may fire.
- **Learner resources:** [NVIDIA Dynamo docs](https://docs.nvidia.com/dynamo/), [NVIDIA technical blog: Dynamo 1 production-ready](https://developer.nvidia.com/blog/nvidia-dynamo-1-production-ready), [Rafay blog on disaggregated inference](https://rafay.co/ai-and-cloud-native-blog/nvidia-dynamo-turning-disaggregated-inference-into-a-production-system).

### Disaggregated inference (prefill/decode separation) — stable at 0.10

- **Frequency this cycle:** 0.10 (3/31). Flat vs 2026-11 (0.09, 3/33).
- **Who named it:** Fireworks (p05) — *"context length, disaggregated prefill, KV cache memory estimation"* as basic LLM knowledge. Baseten Inference Performance (p06) — *"prefill/decode disaggregation, and cache-aware routing"* as hard. Prime Intellect (p10) — *"distributed and disaggregated serving infrastructure such as NVIDIA Dynamo"* as nice-to-have.
- **Trigger status:** Part of the Dynamo/disaggregated combined 2026-11 trigger. Overall rate 0.10 is below the 0.30 bar. NOT FIRED.
- **Decision:** Watch-list. Conceptual substrate (prefill/decode, KV-cache memory estimation, continuous batching) is covered in mod-110 exercise-03. Dedicated disaggregated-serving exercise is a candidate only if frequency reaches ≥0.30.

### Bare-metal networking — sustained signal, escalation trigger NOT fired

- **Frequency this cycle:** 0.35 (11/31) — was 0.42 (2026-11), 0.40 (2026-10), 0.43 (2026-09). Fourth consecutive cycle above the 0.30 role-level threshold.
- **Level-balanced (mid + mid-senior, n=18):** 0.389 for any mention; **hard-requirement-only: 3/18 = 0.167** (Modal p17, vCluster p21, Microsoft Pre-Training p24).
- **Sample size for the escalation trigger:** **n=18 — below the required n≥25.**
- **Status:** The 2026-11 cycle set a specific escalation trigger: "If the 2026-12 cycle shows a focused level-balanced sample (mid + mid-senior, n≥25) with ≥0.30 of mid-level postings listing bare-metal networking as a *hard* requirement (not 'bonus'), warrant an incremental mod-107 exercise." This cycle delivered **neither the sample-size bar nor the hard-requirement rate**. The role-level signal is reproducible but hard-requirement DEPTH remains concentrated at senior/staff postings (Groq Staff Networking p02 — leaf-spine fabrics / VLANs / VRFs / EVPN-VXLAN / NVL72 / Spectrum-X as hard; Anduril Physical Infra p22 — NVLink/InfiniBand/RoCE/Spectrum-X at hundreds-of-GPU scale as hard; CoreWeave AIObs p14 — NVLink/InfiniBand/RoCE fabric behavior as hard at senior IC level). At mid-level the asks continue to be "bonus" (Together AI p01, Cohere GPU p07) or implicit (Cohere Training p08, Prime Intellect p10 debugging-list only).
- **Decision this cycle:** Existing coverage in [`mod-107`](./lessons/mod-107-gpu-computing/) + lab-03 is sufficient at engineer level; ownership stays at [`ai-infra-senior-engineer-learning`](../ai-infra-senior-engineer-learning/). Continue monitoring. A 2027-01 cycle with a more inference/HPC-heavy mid-level sample (n≥25) could still fire this trigger.
- **Learner resources:** [NVIDIA NCCL docs](https://docs.nvidia.com/deeplearning/nccl/user-guide/), [NVIDIA DOCA / NIXL docs](https://docs.nvidia.com/doca/), [MLPerf Training methodology](https://mlcommons.org/benchmarks/training/) for topology-aware placement, [Ultra Ethernet Consortium](https://ultraethernet.org/) for RoCE evolution, [NVIDIA Spectrum-X overview](https://www.nvidia.com/en-us/networking/spectrumx/).

### OpenTelemetry GenAI semantic conventions — first explicit mention, but vendor-side

- **Frequency in sample:** 0.03 (1/31). First explicit mention in posting language across five cycles (was 0 in 2026-10, 0 in 2026-11).
- **Who named it:** **Grafana Labs** (p20, Staff Software Engineer, OpenTelemetry Python Instrumentation (AI Instrumentation), remote Europe): *"8+ years of software development experience with Python ... Core stack is Python and OpenTelemetry; advance the Python OpenTelemetry SDK for Generative AI ... Experience contributing to open-source projects and OpenTelemetry; act as an OpenTelemetry expert within Grafana Labs ... Build Python instrumentation for AI agents and generative AI use cases."*
- **Trigger status:** The 2026-11 cycle set a trigger: "If 2026-12 shows OTel GenAI conventions explicitly named at ≥0.30, propose an incremental mod-108 exercise." Observed: **0.03. Not fired.**
- **Context:** Grafana is hiring the SDK author, not a consumer. This is the clearest vendor-side first-mover signal yet — a major observability vendor specifically staffing the Python `gen_ai.*` instrumentation path. But "AI Infra Engineer consumes `gen_ai.*`" has not yet appeared in posting language. Vanilla OpenTelemetry is named at Lyceum (p11), CoreWeave AIObs (p14), Baseten Platform (p19), Mastercard (p27 — ADOT), Shield AI (p23) — but without the `gen_ai.*` overlay. mod-108 OTel coverage captures the base skill.
- **Decision:** No change. Monitor whether 2027-01 postings start differentiating "OTel GenAI" / "`gen_ai.*` attributes" as a named requirement — likely contingent on the semconv-genai repo moving out of Development status.
- **Learner resources:** [OTel GenAI semantic conventions spec](https://opentelemetry.io/docs/specs/semconv/gen-ai/), [open-telemetry/semantic-conventions-genai repo](https://github.com/open-telemetry/semantic-conventions-genai), [Grafana AI Instrumentation blog](https://grafana.com/blog/), [Greptime GenAI conventions post](https://greptime.com/blogs/2026-05-09-opentelemetry-genai-semantic-conventions).

### Agent orchestration for infra ops — enterprise-SaaS product strategy

- **Frequency in sample:** 0.10 (3/31) — was 0.06, 0.11, 0.23.
- **Who named it:** ServiceNow (p29): *"AI-Native DevOps Engineer ... Confident use of AI coding assistants such as GitHub Copilot or Cursor ... Ability to deploy, operate, and troubleshoot AI-powered services in production ... A2A and MCP protocols"*. Salesforce (p30): *"Expertise building developer tooling that lets developers build production agents, which can include frameworks for multi-agent"*. Groq K8s (p03): *"Experience using coding agents such as Codex, Claude Code, or similar tools in substantive engineering work is valued"* (bonus). Abridge (p31): *"Experience orchestrating across ASR models or LLM models for building various GenAI applications"* (adjacent — closer to agent application dev than infra ops).
- **Status:** Uptick driven by enterprise SaaS (ServiceNow, Salesforce) treating "AI-native" as product strategy rather than infra skill. Below the 0.30 threshold.
- **Decision:** No action. Watch-list.
- **Learner resources:** [Anthropic agent skills docs](https://docs.anthropic.com/en/docs/agents-and-tools/agent-skills), [OpenAI Agents SDK](https://openai.com/index/new-tools-for-building-agents/), [LangGraph docs](https://langchain-ai.github.io/langgraph/).

### Model Context Protocol (MCP)

- **Frequency in sample:** 0.03 (1 posting — ServiceNow p29 "A2A and MCP protocols")
- **Status:** Fifth consecutive cycle in the 0.03-0.06 band. External analysis puts MCP at 17-24% of *agent-framework-tagged* postings — still below the 0.30 bar even inside that favorable sub-sample. Within generalist AI Infra Engineer postings it stays at 0.03-0.06.
- **Decision:** Below threshold. Watch-list.
- **Learner resources:** [modelcontextprotocol.io spec](https://modelcontextprotocol.io/), [Anthropic's MCP intro](https://www.anthropic.com/news/model-context-protocol).

### Ray / KubeRay / Ray Serve / Ray Train

- **Frequency in sample:** 0.10 (3 postings — Cohere Training p08 "Kubernetes; Slurm; Ray"; CoreWeave entry-level p12 names "Ray Serve"; CoreWeave Senior Inf p13 names "Ray Serve"). Flat vs 0.12 last cycle.
- **Status:** Steady but concentrated in a specific set of employers; alternative distributed compute layer already covered conceptually in mod-107.
- **Decision:** Below threshold; extension candidate for a future cycle.
- **Learner resources:** [Ray docs](https://docs.ray.io/en/latest/), [KubeRay](https://github.com/ray-project/kuberay).

### SLURM / HPC scheduling / bare-metal cluster provisioning

- **Frequency in sample:** 0.13 (4 postings — xAI p04, Cohere Training p08, Modal p17, Shield AI p23). Dip vs 0.18 last cycle (sampling composition).
- **Status:** SLURM continues to be dominant in frontier-lab training environments but not the default for the broader AI Infra Engineer market, which is Kubernetes-first. xAI (p04) and Cohere Training (p08) explicitly name it as a hard requirement at frontier-training employers; others treat it as alternate scheduler alongside K8s.
- **Decision:** Below 0.30 at engineer level. Ownership remains with [`ai-infra-senior-engineer-learning`](../ai-infra-senior-engineer-learning/). mod-107 lab-03 gives sufficient engineer-level exposure.
- **Learner resources:** [SLURM docs](https://slurm.schedmd.com/).

### High-performance parallel storage (VAST, Weka, Lustre, DDN, Ceph, GPUDirect Storage)

- **Frequency in sample:** 0.13 (4 postings — CoreWeave AIObs p14 "RDMA/NUMA" and GPU interconnect topologies; Modal p17 bare-metal fleet storage; vCluster p21 "Ceph, Rook, Weka, Longhorn"; Anduril p22 "VAST, DDN, Weka, Lustre"). Dip vs 0.24 last cycle driven by a lighter HPC slice this cycle.
- **Status:** Signal continues to be concentrated at bare-metal / HPC employers (Anduril Physical Infra at full stack; CoreWeave and vCluster at K8s-native-storage layer; Modal at bare-metal fleet).
- **Decision:** Below threshold. Ownership belongs with [`ai-infra-senior-engineer-learning`](../ai-infra-senior-engineer-learning/) alongside bare-metal networking. mod-107 exposure sufficient at engineer level.
- **Learner resources:** [NVIDIA GPUDirect Storage](https://docs.nvidia.com/gpudirect-storage/), [Weka architecture](https://www.weka.io/learn/glossary/), [VAST platform docs](https://www.vastdata.com/).

### AMD ROCm / AWS Trainium / Inferentia / Google TPU

- **Frequency in sample:** 0 postings this cycle. (Was 3 postings at 0.09 last cycle — Anthropic x2, Anduril Staff.) AMD and other accelerator names implicit at Microsoft Pre-Training p24 ("NVIDIA, AMD, and beyond") only.
- **Status:** AMD remains silent in posting language. Microsoft p24 mentions AMD as part of "NVIDIA, AMD, and beyond" accelerator optimization — single-posting hint, not a named requirement.
- **Decision:** No action. Monitor.
- **Learner resources:** [AMD ROCm docs](https://rocm.docs.amd.com/), [AWS Neuron SDK](https://awsdocs-neuron.readthedocs-hosted.com/), [Google Cloud TPU docs](https://cloud.google.com/tpu/docs).

### Container sandboxing (Firecracker, gVisor, Kata Containers)

- **Frequency in sample:** 0 postings this cycle (same as 2026-11, 2026-10). Baseten Platform p19 names "multi-tenant" but not sandbox technology by name; Lyceum (p11) names "multi-tenancy" at the security layer without naming sandboxing.
- **Status:** Highly specialized; only surfaces in postings where the product is code-execution-as-a-service or in security-sensitive enterprises.
- **Decision:** Well below threshold. Better positioned at senior/architect level.
- **Learner resources:** [Firecracker](https://firecracker-microvm.github.io/), [gVisor](https://gvisor.dev/), [Kata Containers](https://katacontainers.io/).

### Kubernetes GPU scheduling via DRA / KAI Scheduler

- **Frequency in sample:** 0 postings this cycle (was 1 at NVIDIA last cycle — vendor-side only). Run:AI explicitly named at Anduril Physical p22 ("Run:ai or similar GPU scheduling/orchestration experience strongly preferred"). KAI named at Shield AI p23 ("KAI, Slurm or other GPU scheduling technologies" preferred).
- **Status:** DRA regressed to zero; KAI and Run:AI mentioned under "or similar" wording. mod-104 covers GPU scheduling at the right level of abstraction; DRA will slot into it as a natural update when it propagates into postings.
- **Decision:** No action. Monitor; mod-104 can incrementally mention DRA on its next content refresh (not a research-cycle addition).
- **Learner resources:** [Kubernetes DRA docs](https://kubernetes.io/docs/concepts/scheduling-eviction/dynamic-resource-allocation/), [NVIDIA KAI Scheduler](https://github.com/NVIDIA/kai-scheduler).

---

## Coverage Map

| Module | Requirements it covers |
|---|---|
| [`mod-101-foundations`](./lessons/mod-101-foundations/) | Python foundations (owned at junior level); Go/Rust exposure |
| [`mod-102-cloud-computing`](./lessons/mod-102-cloud-computing/) | AWS/GCP/Azure; multi-cloud strategy |
| [`mod-103-containerization`](./lessons/mod-103-containerization/) | Docker, multi-stage builds, GPU containers, image security |
| [`mod-104-kubernetes`](./lessons/mod-104-kubernetes/) | K8s CRDs, operators, RBAC, GPU scheduling, Helm |
| [`mod-105-data-pipelines`](./lessons/mod-105-data-pipelines/) | Airflow, Spark, Kafka, DVC, data quality |
| [`mod-106-mlops`](./lessons/mod-106-mlops/) | MLflow, Feast, CI/CD for ML, deployment strategies, retraining |
| [`mod-107-gpu-computing`](./lessons/mod-107-gpu-computing/) | CUDA, GPU cluster ops, DDP/FSDP/DeepSpeed, mixed precision, cost, SLURM exposure, NCCL exposure |
| [`mod-108-monitoring-observability`](./lessons/mod-108-monitoring-observability/) | Prometheus/Grafana/OTel/Jaeger; SLI/SLO; on-call |
| [`mod-109-infrastructure-as-code`](./lessons/mod-109-infrastructure-as-code/) | Terraform, Pulumi, GitOps, policy-as-code, secrets |
| [`mod-110-llm-infrastructure`](./lessons/mod-110-llm-infrastructure/) | vLLM, RAG, vector DBs, guardrails, cost routing, semantic caching, evaluation, fine-tuning |
| [`project-101-basic-model-serving`](./projects/project-101-basic-model-serving/) | End-to-end FastAPI/Docker/K8s/Prometheus serving |
| [`project-102-mlops-pipeline`](./projects/project-102-mlops-pipeline/) | Airflow + MLflow + DVC + K8s CI/CD |
| [`project-103-llm-deployment`](./projects/project-103-llm-deployment/) | vLLM + vector DB + LangChain + K8s GPU + Terraform + Prometheus |

---

## Delta

See [`.aicg/curriculum-plan-delta.json`](./.aicg/curriculum-plan-delta.json). Per the continuity-bias policy, **this cycle proposes zero new modules, exercises, or projects** — the fifth consecutive cycle to reach this conclusion.

The three specific triggers set by the 2026-11 cycle all failed mechanically this cycle:

1. **Dynamo ≥10 postings OR disaggregated serving ≥0.30** → observed Dynamo 3/31 and disaggregated 3/31 (union 5/31 = 0.16). Dynamo clears the 3-posting evidence floor for the first time — a meaningful inflection — but the frequency 0.10 is far below the 0.30 continuity threshold and the ≥10-posting bar.
2. **OTel GenAI explicit ≥0.30** → observed 1/31 (Grafana Labs vendor-side — SDK author, not consumer).
3. **Bare-metal networking escalation (level-balanced n≥25, hard-only rate ≥0.30)** → observed level-balanced n=18 (below the n≥25 size bar) with hard-only rate 3/18 = 0.167.

The sustained above-threshold signals are stable: bare-metal networking at 0.35 (fourth cycle above 0.30, owned senior per rule), Go/Rust/C++ at 0.68 (owned junior per rule), Kubernetes at 0.74, Python at 0.78. GPU/CUDA rebounded to 0.52 and LLM serving rebounded to 0.35 — both sampling-composition driven and both already covered. The Dynamo inflection (1→2→1→3 across four cycles) is the most material trend-change this cycle, but Dynamo remains conceptually covered by mod-110 exercise-03 (KV-cache, prefill/decode, continuous batching are the shared substrate) and well below additions thresholds.

**Trigger carry-forward to 2027-01:**
- **Dynamo ≥5 postings OR disaggregated serving ≥0.20** → propose mod-110 Dynamo/disaggregated-inference exercise. *Rationale: tighter trigger reflects the 3-posting floor clearing this cycle; at ≥5 postings over two consecutive cycles, this is reproducible structural diffusion, not vendor hype.*
- **OTel GenAI conventions explicit ≥0.15** → propose mod-108 LLM-telemetry exercise. *Rationale: first-mover vendor signal appeared this cycle (Grafana Labs); monitor whether consumption-side postings start naming `gen_ai.*`.*
- **Bare-metal networking level-balanced hard-only ≥0.30 at n≥25** → propose mod-107 NCCL-topology/all-reduce-benchmark exercise. *Unchanged from 2026-11 — sample-size bar remains the constraint.*
- **New trigger — agent orchestration for infra ops ≥0.25** → propose mod-110 LLM-DevOps exercise. *Rationale: enterprise-SaaS roles (ServiceNow, Salesforce, Abridge) are starting to specify "AI-native" infra-ops skills; watch whether this spreads to generalist AI Infra Engineer roles.*
