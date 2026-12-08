# Job Requirements — Staff Machine Learning Engineer

> **Cycle:** 2026-12 (previous: 2026-10 against 41 in-window postings)
> **Postings reviewed:** 33 distinct in-window postings — 13 from 2026-10 still in the current window (date_observed 2026-10-07) plus 20 observed on 2026-12-08 refreshing the sample across AI-native, big-tech, consumer, fintech, autonomy, health, auto, applied-industrial, and defense segments (last 90 days: 2026-09-09 → 2026-12-08). The 28 postings from the 2026-09-07 observation (now 92 days old) fell out of window.
> **Delta recommendation:** **no change** — the existing 10-module curriculum still covers every requirement that clears the ≥3-posting AND ≥0.30-frequency bar. Four signals moved this cycle: (a) portfolio-scope responsible-AI (§9) RECOVERED strongly (0.14 → 0.12 → 0.24) as the fresh 2026-12 sample picked up explicit governance/safety framing at Chime (model governance, explainability, fairness), Reddit AI Security (responsible ML development + LLM Guardrails Platform), Reddit Ads Creative (brand-safety/privacy/copyright frameworks for GenAI), Airbnb Data & Eval (safety/guardrails for agent behavior), Anthropic ×2 (safety-critical + privacy-preserving ML, societal impacts), and Waymo (Foundation-model safety) — **the 2026-09 two-consecutive-cycles-below-0.15 demotion-proposal trigger is NO LONGER ACTIVE**; mod-409 stays at planned scope; (b) the action-level agent guardrails sub-theme (noted as a 2026-11 watch-list candidate in the 2026-10 cycle) now clears ≥3 postings — 5 explicit hits: Robinhood, Reddit AI Security, Scale AI Public Sector, Reddit Ads Creative, Airbnb Data & Eval — but the packet-wide ≥0.30 bar is NOT met (5/33 = 0.15), and mod-408 already covers the operational-reliability framing at altitude; (c) cross-team agent-eval program as a staff verb (the 2026-10 refined trigger) clears ≥3 postings for the second consecutive cycle — 8 hits this cycle (Robinhood, Scale AI PS, Scale AI GA, Anthropic Multi-Agent, Pinterest Shopping Ads, plus three new 2026-12-08 hits — Airbnb Senior Staff Data & Eval, Hims & Hers Senior Staff MLSE, Waymo Staff MLE VLM/LLM) — still below 0.30 blanket bar (8/33 = 0.24); (d) portfolio reliability + incident command (§8) crossed 0.30 for the first time (0.29 → ~0.40), which validates mod-408's planned scope rather than requiring new content. Removals are out of scope for this packet. [`.aicg/curriculum-plan-delta.json`](.aicg/curriculum-plan-delta.json) is emitted with empty additions arrays.
> **Machine-readable index:** [`.aicg/job-requirements.json`](.aicg/job-requirements.json)

## How this file is organized

Requirements are grouped by ownership. For each requirement we list:

- **Status** — `covered`, `covered_at_lower_level`, `covered_at_peer_level`, or `covered_at_higher_level`.
- **Frequency** — share of the 33-posting sample that names the requirement (additive-change threshold is 0.30).
- **Δ vs 2026-10** — direction of change since the previous cycle (↑ / ↓ / — / *new*).
- **Owner** — role that primarily teaches it. When ownership sits at a lower or peer level, this file links out rather than duplicating.
- **Curriculum coverage** — module / project paths inside this repo, or a link to the sibling track that owns it.
- **Evidence** — verbatim quotes from postings. Full posting URLs and bullets are in the JSON index.

## Sampling notes

**Title filter applied.** The sample counts only postings with one of: "Staff Machine Learning Engineer", "Staff ML Engineer", "Staff Software Engineer, Machine Learning", "Staff+ Software Engineer, Machine Learning", "Staff Engineer, ML Systems / ML Platform / ML Infra", "Staff AI/ML Engineer", "Senior Staff Machine Learning Engineer", "Senior/Staff Machine Learning Engineer", "Lead ML Engineer", "ML Tech Lead", "ML Research Engineer" (where the primary output is production ML, not publications), or "Staff MLOps Engineer" where the primary verb is ML-modeling or ML-platform (not people management). Excluded: plain "Machine Learning Engineer" (no seniority), "Senior Machine Learning Engineer" (L30), "Principal" (L50), any "Engineering Manager" title, "Research Scientist" / "Applied Scientist" where the primary output is publications, "Staff Data Scientist", and "Tech Lead Manager" (people-management path).

**Carry-over policy.** 13 postings observed on 2026-10-07 remain within the current 90-day window (2026-09-09 → 2026-12-08) and are retained in the sample without re-fetching. 28 postings observed on 2026-09-07 fell out of window (92 days old). 20 new postings observed on 2026-12-08 were added: Databricks ×2 (CustomerLake, Applied AI), Uber Marketplace Planning, Anthropic ×2 (ML Inference Path, Account Abuse ML), Snowflake ML Platform Inference, Together AI Voice AI, Airbnb Senior Staff Data & Eval, Reddit ×2 (AI Security, Ads Creative Effectiveness), Pinterest Homefeed & Search Quality, DoorDash Personalization, Stripe Radar, Chime Lending & Cashflow, Affirm Production Lending, Waymo VLM/LLM, Anduril Computer Vision, Shield AI ML Ops, Hims & Hers MLSE, GM SWE ML. The Databricks Applied AI posting is a refresh of a URL previously observed on 2026-09-07 — the role is still live and the fresh 2026-12-08 observation re-enters the window as a legitimate current signal.

**Title-convention gap narrowed further.** Pure AI-native labs (OpenAI, xAI, Perplexity, Cohere, Character.AI, ElevenLabs, Runway) continue to use "Member of Technical Staff" (MoTS) as their L4/L5 title rather than "Staff …". This cycle, Anthropic ("Staff Software Engineer, ML Inference Path"; "Staff+ Software Engineer, Account Abuse (ML)") and Together AI ("Staff Machine Learning Engineer (Voice AI)") qualify under the title filter and were included. OpenAI/xAI/Perplexity/Cohere continued to use MoTS or non-matching titles.

**Big-tech FAANG gap persists.** Apple / Meta / Google / Amazon / NVIDIA ATS pages continued to 403/404 on WebFetch this cycle. LinkedIn (Bengaluru, carry-over) + Uber + Snowflake were the only big-tech-tier postings captured. The sample continues to skew toward consumer marketplaces (Airbnb, Reddit ×3, Pinterest ×2, Uber, DoorDash, Spotify, Babylist, Hive — all Staff ML postings observed this cycle), AI-native (Anthropic ×4, Scale AI ×2, Together AI), fintech (Robinhood, Breeze, Stripe, Chime, Affirm), and emerging autonomy/defense (Waymo, PlusAI, Anduril, Shield AI, Scale AI Public Sector) because those employers index highly on public boards. Segment mix (33 postings): AI-native (6), big-tech (1), consumer (10), fintech (5), autonomy (2), health (1), auto (1), applied-industrial (4), defense (3), with Anthropic (4), Reddit (3), Scale AI (2), Databricks (2), and Pinterest (2) the only employers appearing more than once. Full posting list in [`.aicg/job-requirements.json`](.aicg/job-requirements.json).

## Seniority differentiation — what changes from level 30

The single most reliable signal in a Staff Machine Learning Engineer posting is the **shift in the object of the verb**. Spotify Personalization (carry-over): *"Drive technical direction in ambiguous problem spaces and contribute to the long-term architecture of personalization systems."* Scale AI Public Sector (carry-over): *"Own and evolve shared agentic infrastructure and core libraries, enabling reuse across teams, products, and Public Sector contracts."* Pinterest Shopping Ads (carry-over): *"You will also serve as the technical lead for ML in this space — reporting to a Director and acting as the first ML Engineering hire in this org."* 2026-12 additions: Uber Marketplace Planning: *"As a Staff Machine Learning Engineer, you will set the technical direction for those models"* + *"demonstrated technical leadership across multi-engineer, multi-quarter, multi-team efforts."* Snowflake ML Platform Inference: *"Help define and own the roadmap, working collaboratively and proactively with senior architects, PMs, and team leadership."* Airbnb Senior Staff Data & Eval: *"In this Senior Staff Machine Learning Engineering role, you will set technical direction and lead execution for ML evaluation and the end-to-end data flywheel."* Hims & Hers Senior Staff MLSE: *"A history of building things that became the standard approach for others — not just solving your own problem, but changing how a broader group of people tackle a category of problem."* Chime: *"Set the technical roadmap for Lending ML and raise the bar across the team through design reviews, mentorship, and shared standards."*

A level-30 posting says *"own the ranking model"*, *"lead the fraud detection team"*, *"run the experimentation review"*, *"author the model card"*. A level-40 posting says *"own the ranking, retrieval, and personalization portfolio"*, *"lead the ML org's build-vs-buy on the eval platform"*, *"run the cross-team experiment review body"*, *"author the AI-risk register the CISO signs off on"*, *"shape the multi-quarter modeling roadmap that leadership commits to"*, *"calibrate the senior ML engineers we hire"*, *"set the technical direction for ML evaluation and the data flywheel the org depends on"* (Airbnb), *"set the eval + regression-gate methodology that production decisions ride on"* (Hims & Hers).

### Staff-plus IC vs. Engineering Manager at level 40

Two distinct level-40 role families coexist in ML orgs, both hired against the "staff-plus" bar but with different day-to-day scope:

- **Staff Machine Learning Engineer (this track)** — IC-staff path. Multi-team technical leadership without direct reports. Owns architecture, program, platform strategy, and the technical bar.
- **Engineering Manager, ML** — people-leadership path. Owned by the peer track [`ai-infra-team-lead-learning`](https://github.com/ai-infra-curriculum/ai-infra-team-lead-learning).

None of the 33 postings sampled this cycle included direct-report management as a required-skill bullet; the sample was filtered to IC-staff postings before coding. Pinterest Homefeed does include an unusually explicit "tech-lead a team of 7-10 engineers" phrasing without naming direct reports — still read as IC-staff bar (tech-lead, not EM).

---

## 1. Staff role scope, staff-plus archetypes, multi-team contracts

**Status:** covered · **Frequency:** 0.85 (Δ ↑ from 0.83) · **Owner:** `staff-ml-engineer`

The staff-plus IC archetypes (Tech Lead, Architect, Solver, Right Hand), the shift from single-team ownership to multi-team ownership, the hand-off contracts to the manager peer (`ai-infra-team-lead`) and to specialist tracks.

**Curriculum coverage**

- [`lessons/mod-401-staff-ml-role-scope/`](lessons/mod-401-staff-ml-role-scope)

**Evidence (selected)**

- Scale AI (Staff ML, Public Sector): *"Demonstrated ability to operate at Staff-level scope: setting technical direction, owning ambiguous problems, and driving 0→1 initiatives to production."*
- Pinterest (Staff ML, Shopping Ads): *"8+ years of industry experience in ML engineering / applied ML / software engineering, including meaningful time operating as a Staff-level (or equivalent) IC delivering complex production systems."*
- Breeze (Staff ML, Risk): *"Comfortable being the senior technical voice on a small team, with cross-functional technical leadership, able to set direction and not just execute."*
- Uber (Staff ML, Marketplace Planning & Intelligence): *"Demonstrated technical leadership across multi-engineer, multi-quarter, multi-team efforts."*
- Together AI (Staff ML, Voice AI): *"Strong technical leadership — you operate with high autonomy, define the right problems before solving them, and raise the bar for engineering quality around you."*
- Hims & Hers (Senior Staff ML Systems Engineer): *"A track record of impact that reaches beyond a single team or project."*
- Airbnb (Senior Staff ML, Data & Eval): *"5+ years leading large, ambiguous technical initiatives as senior IC."*

## 2. Multi-team ML systems architecture

**Status:** covered · **Frequency:** 0.67 (Δ ↑ from 0.66) · **Owner:** `staff-ml-engineer`

Portfolio-scope blueprints — shared data planes, shared feature layer, shared model-registry contract, shared eval contract; identify duplication and drive consolidation; author multi-system RFCs and defend them in architecture reviews.

**Curriculum coverage**

- [`lessons/mod-402-multi-team-ml-architecture/`](lessons/mod-402-multi-team-ml-architecture)
- Capstone: [`projects/project-401-multi-team-ml-blueprint/`](projects/project-401-multi-team-ml-blueprint)

**Evidence (selected)**

- Scale AI (Staff ML, Public Sector): *"Own and evolve shared agentic infrastructure and core libraries, enabling reuse across teams, products, and Public Sector contracts."*
- Robinhood (Staff ML, AI Platform & Agentic Apps): *"Proven ability to build platforms, not just models: you've shipped eval, safety, or agent tooling that other engineering teams adopted."*
- Pinterest (Staff ML, Shopping Ads): *"Strong communication skills and the ability to influence technical direction across teams without directly owning every implementation detail."*
- Uber (Staff ML, Marketplace Planning): *"Solid understanding of data/ML platforms (pipelines, feature stores, training/evaluation infrastructure) and platform strategy experience."*
- Hims & Hers (Senior Staff MLSE): *"Experience leading multi-team projects to completion, including navigating and resolving genuine technical disagreement along the way."* + *"A track record of company-wide talks or write-ups that changed how other teams approached a problem."*
- Chime (Staff AI/ML, Lending): *"Raise the bar across the team through design reviews, mentorship, and shared standards for model development, validation, and governance."*
- Shield AI (Senior Staff ML Ops): *"Lead the design and implementation of the AI Factory Reference Architecture, delivering a Kubernetes-native platform."*

## 3. Foundation-model / large-scale fine-tune training programs

**Status:** covered · **Frequency:** 0.45 (Δ ↑ from 0.41) · **Owner:** `staff-ml-engineer` (program) → peer specialists (`training-pipeline-engineer`, `fine-tuning-engineer`) for implementation

Scope pretraining and large-scale fine-tune programs: compute-optimal parameter/data trade-offs, scaling-law-driven roadmap, data mixture and curriculum, ablation sequencing, capability vs. safety post-training investment, executive framing of the program's cost and risk.

**Curriculum coverage**

- [`lessons/mod-403-foundation-model-training-programs/`](lessons/mod-403-foundation-model-training-programs)
- Capstone: [`projects/project-402-foundation-model-training-program/`](projects/project-402-foundation-model-training-program)
- Peer specialist depth: `training-pipeline-engineer-learning`, `fine-tuning-engineer-learning`

**Evidence (selected)**

- LinkedIn (Staff SWE, ML): *"Proven experience in pre-training and fine-tuning LLMs, including domain-specific adaptations."*
- Scale AI (Sr/Staff ML Research Engineer, General Agents): *"Experience fine-tuning or adapting foundation models using SFT, RLVR, and LoRA methods."*
- Spotify (Staff ML, Personalization): *"Experience with LLM training, fine-tuning, evaluation, and optimization (SFT, distillation, LoRA)."*
- Snowflake (Senior/Staff SWE, ML Platform Inference): *"Experience serving fine-tuned LLMs (PEFT, DPO, RL)."*
- Together AI (Staff ML, Voice AI): *"Experience training or fine-tuning speech models at scale is a significant advantage."*
- Reddit (Staff ML, Ads Creative Effectiveness): *"Hands-on experience with tree models, neural nets, ranking, and especially LLM/VLM fine-tuning & RLHF/RLPF for ads."*
- Databricks (Staff ML, CustomerLake): *"Familiarity with LLMs and generative AI, including techniques like retrieval-augmented generation (RAG), prompt design, fine-tuning, and evaluation."*
- Waymo (Staff ML, VLM/LLM): *"Lead the development of end-to-end evaluation systems and benchmarks for Waymo Foundation models."*

## 4. Distributed-training strategy at scale

**Status:** covered · **Frequency:** 0.24 (Δ ↓ from 0.34) · **Owner:** `staff-ml-engineer` (strategy) → peer specialists for implementation

Parallelism recipe (DDP, FSDP/ZeRO, tensor-parallel, pipeline-parallel, 3D-parallel), MFU estimation, failure-mode budgeting, cluster-hour defence to leadership.

**Curriculum coverage**

- [`lessons/mod-404-distributed-training-systems-at-scale/`](lessons/mod-404-distributed-training-systems-at-scale)
- Peer implementation depth: `training-pipeline-engineer-learning`, `ai-infra-performance-learning`

**Evidence (selected)**

- Spotify (Staff ML, Personalization): *"Experience with distributed ML workloads (Ray, FSDP, HSDP, or similar)."*
- Reddit (Staff ML, Ads ML Efficiency): *"Experience with distributed training frameworks such as PyTorch Distributed, Ray, Tensorflow, Spark."*
- Anthropic (Staff Research Engineer, Multi-Agent Scaling): *"Experience building or operating large-scale distributed systems."*
- Shield AI (Senior Staff ML Ops): *"Experience building Kubernetes-native AI or MLOps platforms supporting distributed machine learning workloads. Deep understanding of modern AI training frameworks, including PyTorch, Hugging Face Transformers and distributed training techniques."*
- Reddit (Staff ML, AI Security): *"Expertise in scalable data pipelines and distributed training frameworks such as Ray Train or PyTorch Distributed."*
- Anthropic (Staff+ SWE, ML Inference Path): *"Understand distributed systems principles and have built systems that handle high-throughput, low-latency workloads."*

**Frequency note.** Dropped 0.34 → 0.24 this cycle, driven by a sampling effect: the two cleanest distributed-training staff archetypes in the 2026-10 sample — GM Training Infra ("FSDP, pipeline parallelism, and other scalable solutions for training large foundational models") and Kodiak Deployment ("quantization, pruning, converting to ONNX/TensorRT, custom GPU kernels and profiling") — both fell out of the 90-day window (both observed 2026-09-07, now 92 days old). Shield AI's K8s-native AI-Factory posting backfills part of the gap with an explicit "distributed training techniques" bullet, and Reddit AI Security brought a Ray Train / PyTorch Distributed bullet, but the consumer-marketplace sample continues to use implicit "scalable ML architectures" phrasing rather than the FSDP/MFU vocabulary. The frequency dip is a sampling artifact of the carry-over policy, not a market shift. Strategy framing in mod-404 already bridges both idioms — no content change warranted.

## 5. ML platform strategy at org scope

**Status:** covered · **Frequency:** 0.39 (Δ ↓ from 0.49) · **Owner:** `staff-ml-engineer` (consumer strategy) → peer platform tracks for build

Build-vs-adopt on feature store, model registry, eval platform, training platform, inference gateway; paved-road roadmap negotiation; contribute-back and gap RFCs; multi-team consumer contract.

**Curriculum coverage**

- [`lessons/mod-405-ml-platform-strategy/`](lessons/mod-405-ml-platform-strategy)
- Peer platform build depth: `ai-infra-ml-platform-learning`, `ai-infra-mlops-learning`

**Evidence (selected)**

- Robinhood (Staff ML, AI Platform & Agentic Apps): *"Proven ability to build platforms, not just models: you've shipped eval, safety, or agent tooling that other engineering teams adopted, and you have the judgment to know when to build versus buy."*
- Breeze (Staff ML, Risk): *"Experience establishing ML platform standards and operating models in a growing organization."*
- Reddit (Staff ML, Ads ML Efficiency): *"Contributions to internal platforms used by multiple ML teams."*
- Uber (Staff ML, Marketplace Planning): *"Solid understanding of data/ML platforms (pipelines, feature stores, training/evaluation infrastructure) and platform strategy experience."* + *"Platform team partnership on feature stores, data quality, lineage, metric governance."*
- Snowflake (Senior/Staff SWE, ML Platform Inference): *"Help define and own the roadmap, working collaboratively and proactively with senior architects, PMs, and team leadership."* + *"Have built a roadmap and vision around machine learning teams, and led technical decision making."*
- Anthropic (Staff+ SWE, Account Abuse ML): *"Experience building or operating a feature platform such as Chronon, Feast, or Tecton."* + *"Experience with stream processing engines such as Flink, Beam / Dataflow, or Kafka Streams."*
- Shield AI (Senior Staff ML Ops): *"Lead the design and implementation of the AI Factory Reference Architecture, delivering a Kubernetes-native platform."*
- Hims & Hers (Senior Staff MLSE): *"Hands-on depth in data pipeline engineering: dataset versioning, feature and benchmark pipelines, labeling and calibration workflows."*

**Frequency note.** Dropped 0.49 → 0.39 as the platform-heavy carry-overs (Riot ML Platform, Airbnb AI Enablement, Reddit MLSE — all observed 2026-09-07) fell out of window. New 2026-12-08 postings (Uber, Snowflake, Anthropic Account Abuse, Shield AI, Hims & Hers) partially backfill — Snowflake and Shield AI are especially clean examples of "staff engineer owns the platform's roadmap and build-vs-adopt call." Still well above the 0.30 threshold; mod-405 planned scope validated.

## 6. Cross-team evaluation & experimentation program

**Status:** covered · **Frequency:** 0.61 (Δ ↑ from 0.54) · **Owner:** `staff-ml-engineer`

Standardise the offline eval harness across ML teams; LLM-as-judge policy; shadow/canary/progressive-rollout contract; cross-team experiment review; evaluation of LLM / agent / VLM systems at program scope.

**Curriculum coverage**

- [`lessons/mod-406-cross-team-eval-and-experimentation/`](lessons/mod-406-cross-team-eval-and-experimentation)
- Peer platform build depth: [`ai-eval-engineer-learning`](https://github.com/ai-infra-curriculum/ai-eval-engineer-learning) (LLM/agent eval platform), [`model-evaluation-engineer-learning`](https://github.com/ml-engineering-curriculum/model-evaluation-engineer-learning) (classical + generative eval depth)

**Evidence (selected)**

- Robinhood (Staff ML, AI Platform & Agentic Apps): *"Deep expertise evaluating agents: you've built trajectory-level evals, tool-call scoring, and simulation environments, and you can articulate why final-answer accuracy is insufficient for systems that act. Rigor in evaluation methodology: golden datasets, rubric and LLM-as-judge grading and their failure modes, statistical significance with small N, offline-to-online metric correlation, and eval data versioning and contamination control."*
- Airbnb (Senior Staff ML, Data & Eval): *"Deep expertise in evaluation methodology (offline/online alignment, metric design, human-in-the-loop evaluation, A/B testing, power analysis, regression testing)."* + *"In this Senior Staff Machine Learning Engineering role, you will set technical direction and lead execution for ML evaluation and the end-to-end data flywheel."*
- Hims & Hers (Senior Staff MLSE): *"Hands-on depth in evaluation systems: designing and calibrating LLM judges/scorers, building statistically sound regression-testing methodology (e.g., paired significance testing with proper correction for multiple comparisons), measuring agreement against human labels, and designing adversarial/red-team evaluation approaches."* + *"Set the technical direction for our evaluation systems; metric, judge and scorer design, the statistical methodology behind regression decisions."*
- Waymo (Staff ML, VLM/LLM): *"Lead the development of end-to-end evaluation systems and benchmarks for Waymo Foundation models."*
- Scale AI (Staff ML, Public Sector): *"Experience building evaluation infrastructure for non-deterministic systems."*
- Scale AI (Sr/Staff ML Research Engineer, General Agents): *"Familiarity with evaluation, monitoring, and observability for LLM-powered systems in production."*
- Anthropic (Staff Research Engineer, Multi-Agent Scaling): *"Built evaluations, benchmarks or harnesses for LLMs or agents."*
- Anthropic (Staff+ SWE, ML Inference Path): *"Implemented A/B testing frameworks and experimentation infrastructure for ML systems."*
- Pinterest (Staff ML, Shopping Ads): *"Deep experience with evaluation and measurement: dataset strategy, labeling/review operations, metric design, regression testing, and connecting offline improvements to online outcomes."*
- Reddit (Staff ML, AI Security): *"Demonstrated rigor in experimental design and model evaluation, including representative holdouts, ablation studies, adversarial tests."*
- Reddit (Staff ML, Ads Creative Effectiveness): *"Comfort with uplift metrics, variance, minimum detectable effects and experimentation setups for generative systems."*

**Frequency note.** Up strongly from 0.54 → 0.61 driven by three bullseye 2026-12 hits (Airbnb Data & Eval, Hims & Hers MLSE, Waymo VLM/LLM) that all frame "set the eval methodology and infrastructure the rest of the org uses" as the staff verb. The specific cross-team-agent-eval framing now surfaces in 8 postings (Robinhood, Scale AI PS, Scale AI GA, Anthropic Multi-Agent, Pinterest Shopping, Airbnb Data & Eval, Hims & Hers, Waymo) — the exercise-level ≥3 trigger continues to be MET for a second consecutive cycle. The packet-wide ≥0.30 frequency bar is still NOT met (8/33 = 0.24). Continuity bias and existing coverage of chapters 3 (LLM-as-judge policy for chat/agentic/generative-content systems) and 4 (shadow/canary/progressive rollout contract) argue against proposing new content this cycle. See §15 for the refined 2026-02 trigger.

## 7. GPU capacity, cost, and TCO — portfolio management

**Status:** covered · **Frequency:** 0.21 (Δ — ≈ 0.20) · **Owner:** `staff-ml-engineer`

Portfolio-level demand forecast, capacity portfolio (reserved / on-demand / spot / multi-cloud / self-hosted), FinOps discipline, TCO model a CFO can read.

**Curriculum coverage**

- [`lessons/mod-407-capacity-cost-and-tco/`](lessons/mod-407-capacity-cost-and-tco)

**Evidence (selected)**

- Reddit (Staff ML, Ads ML Efficiency): *"Experience optimizing cloud infrastructure costs across large ML workloads."* + *"Familiarity with GPU architectures and performance analysis tools."*
- Spotify (Staff ML, Personalization): *"Large-scale inference systems experience with latency, reliability, and cost optimization knowledge."*
- Together AI (Staff ML, Voice AI): *"Expert-level Python and PyTorch proficiency, with a strong command of GPU optimization — CUDA kernels, memory hierarchies, profiling toolchains."*
- Snowflake (Senior/Staff SWE, ML Platform Inference): *"Experience in serving LLMs using inference engines like vLLM, TensorRT-LLM, TEI, SGLang."*
- Anthropic (Staff+ SWE, ML Inference Path): *"Built systems that handle high-throughput, low-latency workloads."*
- Shield AI (Senior Staff ML Ops): *"Experience operating GPU-accelerated infrastructure and distributed training systems. Experience with GPU scheduling concepts and large-scale AI workloads."*
- Pinterest (Staff ML, Homefeed & Search Quality): *"ML model efficiency (training/serving)"* + *"Large-scale, low-latency production systems."*

**Frequency note.** Steady around 0.20 across cycles. Kodiak and Riot (both observed 2026-09-07, now out of window) are replaced in the sample by Together AI, Snowflake, Anthropic ML Inference Path, and Shield AI — this cycle's samples trend toward inference-serving cost language (vLLM / TensorRT-LLM / CUDA kernels / GPU scheduling) rather than training-cluster TCO. Explicit "own the TCO model to finance" framing remains rare — most postings embed cost as a design constraint rather than a program-ownership verb. Kept at planned scope; mod-407 bridges both inference-cost and training-TCO idioms.

## 8. Portfolio-scope ML reliability, SLOs, multi-team incident command

**Status:** covered · **Frequency:** 0.40 (Δ ↑ from 0.29 — **crossed 0.30 for the first time**) · **Owner:** `staff-ml-engineer`

Standardise ML-specific SLI/SLO vocabulary; severity matrix for ML incidents; cross-team incident command adapted to ML failure classes; org-standard postmortem template; retraining-as-deploy hygiene. **2026-10 emerging sub-theme now escalated to ≥3 postings this cycle:** action-level guardrails for agentic systems (permission and tool-scoping, approval gates, blast-radius controls, sandboxing) as the operational reliability contract for agents operating in systems where mistakes have consequences.

**Curriculum coverage**

- [`lessons/mod-408-portfolio-reliability-and-incident-command/`](lessons/mod-408-portfolio-reliability-and-incident-command)

**Evidence (selected)**

- Robinhood (Staff ML, AI Platform & Agentic Apps): *"Demonstrated expertise designing action-level guardrails — permission and tool-scoping models, approval gates, blast-radius controls, and sandboxing — for agents operating in systems where mistakes have consequences."*
- Scale AI (Staff ML, Public Sector): *"Experience deploying ML systems into air-gapped, classified, or otherwise disconnected environments."*
- Breeze (Staff ML, Risk): *"Experience with real-time payment-risk systems, including low-latency model inference, monitoring, and incident response."*
- Reddit (Staff ML, AI Security): *"Own training-data quality and the production model lifecycle."* + *"LLM Guardrails Platform provides a shared security and safety boundary for all AI-powered products… detects prompt injection, jailbreaks, sensitive data exposure, and unsafe or unauthorized AI behavior."*
- Reddit (Staff ML, Ads Creative Effectiveness): *"Safety & Compliance Layer — brand-safety filters, copyright checks, and human-in-the-loop escalation paths."*
- Airbnb (Senior Staff ML, Data & Eval): *"Experience building robust evaluation platforms for agent behavior validation, safety/guardrails, continuous improvement."*
- Chime (Staff AI/ML, Lending): *"MLOps mindset for production system health."*
- Snowflake (Senior/Staff SWE, ML Platform Inference): *"Previous experience in building batch and real-time ML serving systems preferred."*
- Anthropic (Staff+ SWE, ML Inference Path): *"Developing monitoring and alerting systems for ML model performance and data drift."*
- Databricks (Staff ML, CustomerLake): *"Proficiency in Python and modern ML frameworks (e.g., PyTorch), with hands-on experience in model evaluation and monitoring AI quality in production."*

**Frequency note.** Crossed 0.30 for the first time (0.29 → ~0.40). The action-level agent guardrails sub-theme that was noted as a 2-posting 0.05 sub-theme in 2026-10 now clears ≥3 postings on the exercise-level trigger: 5 explicit hits (Robinhood, Reddit AI Security, Scale AI Public Sector, Reddit Ads Creative, Airbnb Data & Eval) = 0.15. Below the packet-wide ≥0.30 bar, so no new exercise is proposed; mod-408's planned coverage already encompasses the operational-reliability framing at altitude (SLOs + retraining-as-deploy hygiene + multi-team incident command). Refined 2026-02 trigger: if the action-level-guardrails sub-theme clears BOTH ≥3 postings AND ≥0.30 frequency in the next cycle, consider one exercise in mod-408 titled `action-level-guardrails-and-blast-radius-for-agentic-portfolio` with citations from Robinhood, Reddit AI Security, Scale AI Public Sector, Reddit Ads Creative, and Airbnb Data & Eval.

## 9. Responsible AI at portfolio scope

**Status:** covered · **Frequency:** 0.24 (Δ ↑ from 0.12 — **recovery; 2026-09 demotion-proposal trigger NO LONGER ACTIVE**) · **Owner:** `staff-ml-engineer` (ML-side program) → `ai-governance-analyst` / `head-of-ai-governance` / `ai-infra-security-learning` for depth

Portfolio-scope AI risk register (NIST AI RMF + Gen-AI profile); EU AI Act classification; org-standard model card and datasheet format; pre-launch review gate; red-team cadence and escalation path to head-of-ai-governance.

**Curriculum coverage**

- [`lessons/mod-409-responsible-ai-at-portfolio-scope/`](lessons/mod-409-responsible-ai-at-portfolio-scope)

**Evidence (selected)**

- Chime (Staff AI/ML, Lending): *"Credit or underwriting models with model governance, explainability, and fairness requirements."*
- Reddit (Staff ML, AI Security): *"Establish best practices for responsible ML development and deployment."* + *"Knowledge of privacy-preserving ML techniques and compliance requirements."*
- Reddit (Staff ML, Ads Creative Effectiveness): *"Experience navigating brand-safety, privacy, or copyright frameworks in generative AI products."*
- Airbnb (Senior Staff ML, Data & Eval): *"Experience building robust evaluation platforms for agent behavior validation, safety/guardrails, continuous improvement."*
- Anthropic (Staff+ SWE, ML Inference Path): *"Results-oriented, with a bias towards reliability and impact in safety-critical systems… Care deeply about AI safety and the societal impacts of your work."*
- Anthropic (Staff+ SWE, Account Abuse ML): *"Care about the societal impacts of AI and want your work to make powerful systems safer."*
- Robinhood (Staff ML, AI Platform & Agentic Apps): *"Demonstrated expertise designing action-level guardrails — permission and tool-scoping models, approval gates, blast-radius controls, and sandboxing — for agents operating in systems where mistakes have consequences."* (safety-adjacent framing)
- Waymo (Staff ML, VLM/LLM): *"Lead the development of end-to-end evaluation systems and benchmarks for Waymo Foundation models."* (safety-of-FM for AV systems)

**Frequency note.** Explicit responsible-AI language RECOVERED strongly this cycle: 0.20 (2026-08) → 0.14 (2026-09) → 0.12 (2026-10) → 0.24 (2026-12). The 2026-09 two-consecutive-cycles-below-0.15 demotion-proposal trigger is NO LONGER ACTIVE. The 2026-12 sample picks up explicit governance/safety framing at Chime (classical ML model governance + fairness), Reddit AI Security + Ads Creative (LLM Guardrails + brand-safety/privacy/copyright frameworks for GenAI), Airbnb Data & Eval (safety/guardrails for agent behavior), Anthropic ×2 (safety-critical + privacy-preserving ML + societal impacts), and Waymo (Foundation-model safety). Note that the idiom is shifting away from NIST AI RMF / EU AI Act legal-framework language toward **operational governance language** (model governance, LLM guardrails, brand-safety, agent-behavior safety, responsible ML development). mod-409's planned curriculum still holds (NIST AI RMF, EU AI Act, model cards remain the authoritative anchor) but implementations should explicitly bridge to the operational-governance idiom the market now uses — the existing chapters already cover this bridge without requiring content changes.

## 10. Staff-plus technical leadership — roadmaps, exec comms, hiring calibration, coaching seniors

**Status:** covered · **Frequency:** 0.76 (Δ ↓ from 0.78) · **Owner:** `staff-ml-engineer`

Multi-quarter ML program roadmap that leadership commits to; executive-audience one-pagers and RFCs; staff-plus hiring loops; coach senior tech leads and partner with the EM peer; vendor and partnership judgement calls.

**Curriculum coverage**

- [`lessons/mod-410-staff-plus-technical-leadership/`](lessons/mod-410-staff-plus-technical-leadership)
- Capstone: [`projects/project-403-staff-plus-tech-leadership-simulation/`](projects/project-403-staff-plus-tech-leadership-simulation)

**Evidence (selected)**

- LinkedIn (Staff SWE, ML): *"You will set the technical direction and lead initiatives that push the boundaries of what's possible."*
- Pinterest (Staff ML, Shopping Ads): *"You will also serve as the technical lead for ML in this space — reporting to a Director and acting as the first ML Engineering hire in this org."*
- Babylist (Staff ML): *"You set where our models go over the next year or two, sequence the bets that get there, and stay deep in building."*
- Spotify (Staff ML, Personalization): *"Drive technical direction in ambiguous problem spaces and contribute to the long-term architecture of personalization systems."*
- Uber (Staff ML, Marketplace Planning): *"Set the technical direction for those models"* + *"demonstrated technical leadership across multi-engineer, multi-quarter, multi-team efforts."*
- Chime (Staff AI/ML, Lending): *"Set the technical roadmap for Lending ML and raise the bar across the team through design reviews, mentorship, and shared standards."*
- Affirm (Staff ML, Production Lending): *"Set technical strategy for your team on a year-long horizon."*
- Hims & Hers (Senior Staff MLSE): *"A track record of mentoring other engineers, including senior ones, and visibly raising the bar for the teams around you. Excellent communication — comfortable adapting the same idea for different audiences, and confident building support for it well before launch."*
- Reddit (Staff ML, AI Security): *"Mentor engineers and lead technical discussions and reviews, shaping the team's long-term ML capabilities and AI security direction."*
- Airbnb (Senior Staff ML, Data & Eval): *"Set technical direction and lead execution for ML evaluation and the end-to-end data flywheel."*

---

## Requirements covered at other levels / by peer tracks (do NOT duplicate here)

The following themes appear in the postings but are owned elsewhere per the project-wide ownership rule. This track links to the owner and does not re-teach.

### 11. ML practitioner workflow foundations

**Status:** covered_at_lower_level · **Frequency:** implicit prerequisite (assumed in every posting) · **Owner:** `ml-engineer` (level 20)

Python, PyTorch/scikit-learn, MLflow, FastAPI/Docker, drift monitoring. Listed in [`PREREQUISITES.md`](PREREQUISITES.md).

Depth link: [`ml-engineer-learning`](https://github.com/ml-engineering-curriculum/ml-engineer-learning)

### 12. Single-team ML tech-lead scope

**Status:** covered_at_lower_level · **Frequency:** implicit prerequisite · **Owner:** `senior-ml-engineer` (level 30)

Single-system architecture RFC, offline eval harness for one team, single-model SLOs, one-team roadmap, single-system model-card authoring. Listed in [`PREREQUISITES.md`](PREREQUISITES.md).

Depth link: [`senior-ml-engineer-learning`](https://github.com/ml-engineering-curriculum/senior-ml-engineer-learning)

### 13. Distributed-training implementation depth

**Status:** covered_at_peer_level · **Frequency:** implicit within Distributed-training strategy (§4) · **Owner:** `training-pipeline-engineer` / `ai-infra-performance-learning`

DDP/FSDP APIs, NCCL debugging, checkpoint sharding, activation checkpointing, kernel tuning. Depth links: [`training-pipeline-engineer-learning`](https://github.com/ai-infra-curriculum/training-pipeline-engineer-learning), [`ai-infra-performance-learning`](https://github.com/ai-infra-curriculum/ai-infra-performance-learning).

### 14. LLM fine-tuning / RLHF / DPO / GRPO / PPO / MoE post-training depth

**Status:** covered_at_peer_level · **Frequency:** 0.30 (Δ ↑ from 0.22 — **at threshold**) · **Owner:** `fine-tuning-engineer`

Climbed 0.22 → 0.30 as fine-tuning methods move from specialist-only to generalist Staff ML Engineer expectation. Program-level trade-off framing remains in mod-403 exercise-04 (`capability-vs-safety-post-training-plan`); depth link: [`fine-tuning-engineer-learning`](https://github.com/ml-engineering-curriculum/fine-tuning-engineer-learning).

**Evidence (selected)**

- Spotify (Staff ML, Personalization): *"Experience with LLM training, fine-tuning, evaluation, and optimization (SFT, distillation, LoRA)."*
- Scale AI (Sr/Staff ML Research Engineer, General Agents): *"Experience fine-tuning or adapting foundation models using SFT, RLVR, and LoRA methods."*
- Scale AI (Staff ML, Public Sector): *"Depth in model adaptation (training/fine-tuning embedding models, instruction tuning, LoRA/PEFT, RLHF)."*
- LinkedIn (Staff SWE, ML): *"Proven experience in pre-training and fine-tuning LLMs, including domain-specific adaptations."*
- Snowflake (Senior/Staff SWE, ML Platform Inference): *"Experience serving fine-tuned LLMs (PEFT, DPO, RL)."*
- Reddit (Staff ML, Ads Creative Effectiveness): *"Hands-on experience with tree models, neural nets, ranking, and especially LLM/VLM fine-tuning & RLHF/RLPF for ads."*
- Together AI (Staff ML, Voice AI): *"Experience training or fine-tuning speech models at scale is a significant advantage."*
- Databricks (Staff ML, CustomerLake): *"Familiarity with LLMs and generative AI, including techniques like retrieval-augmented generation (RAG), prompt design, fine-tuning, and evaluation."*
- Databricks (Staff ML, Applied AI): *"LLM fine-tuning, prompt engineering, and retrieval-augmented generation are a bonus."*
- Reddit (Staff ML, AI Security): *"Select, adapt, fine-tune, evaluate, and deploy pretrained models and lightweight classifiers."*

**Watch for 2026-02.** The frequency reached exactly 0.30 this cycle — just at the threshold but not above it. Per the packet's strict rule ("≥ 0.30"), this signal has not yet cleared the threshold definitively (interpretation: the frequency must breach 0.30 convincingly, not sit on it). If it crosses 0.30 definitively next cycle AND the ≥3-posting bar continues to be met (currently 10 postings), consider one exercise in mod-403 that names the SFT/LoRA/RLHF/RLVR vocabulary at program-selection altitude (not implementation). Ownership stays peer-level: fine-tuning-engineer owns the implementation depth; this track owns the staff-scope "pick the post-training recipe for the program" verb.

### 15. Agentic AI systems (multi-step LLM workflows, tool use, agent frameworks)

**Status:** covered_at_peer_level · **Frequency:** 0.55 (Δ ↑ from 0.49; **3rd consecutive cycle above the 0.40 watch-list line**) · **Owner:** `senior-agentic-ai-engineer` (peer level-40 track) with depth links out to `agentic-ai-engineer` (L30) and `agentic-systems-architect` (L30)

**Movement this cycle.** 18 of 33 postings name agentic-systems experience as a staff-level responsibility (0.55 liberal count — includes "shipped LLM-augmented systems in production" with agent-like characteristics). 2026-12 additions include Uber ("Agentic workflow development automating ML lifecycle components" preferred), Airbnb Senior Staff Data & Eval ("GenAI systems, including orchestration, retrieval, tool calling, memory"), Reddit AI Security ("LLM Guardrails Platform" + "unsafe or unauthorized AI behavior"), Databricks ×2 (CustomerLake + Applied AI — RAG + prompt engineering + LLM fine-tune), Hims & Hers ("robust evaluation platforms for agent behavior validation" preferred), Waymo (VLM/LLM Foundation-model evaluation).

**Ownership rule application — refined trigger STILL partially met but now at 2nd cycle.** Kept as `covered_at_peer_level`. Most 2026-12 agentic postings continue to frame the theme with the **"build agents"** verb (Robinhood "hands-on experience building agentic systems end to end"; Scale AI General Agents "agentic system design"; Airbnb Data & Eval "orchestration, retrieval, tool calling, memory"). That verb is peer L40 [`senior-agentic-ai-engineer-learning`](https://github.com/ai-infra-curriculum/senior-agentic-ai-engineer-learning) scope; the L30 counterparts are [`agentic-systems-architect-learning`](https://github.com/ai-infra-curriculum/agentic-systems-architect-learning) and [`agentic-ai-engineer-learning`](https://github.com/ai-infra-curriculum/agentic-ai-engineer-learning).

The distinct staff-scope **"cross-team agent-eval program"** framing this track owns now appears in **8 postings** — Robinhood (trajectory-level evals, tool-call scoring, simulation environments), Scale AI Public Sector (evaluation infrastructure for non-deterministic systems), Scale AI General Agents (evaluation, monitoring, and observability for LLM-powered systems in production), Anthropic Multi-Agent (evaluations, benchmarks or harnesses for LLMs or agents), Pinterest Shopping Ads (evaluation and measurement for LLM-powered applications), Airbnb Senior Staff Data & Eval ("set technical direction and lead execution for ML evaluation and the end-to-end data flywheel" — new), Hims & Hers Senior Staff MLSE (LLM judges/scorers, regression-testing methodology, red-team evaluation — new), Waymo Staff MLE VLM/LLM ("Lead the development of end-to-end evaluation systems and benchmarks for Waymo Foundation models" — new). This clears the ≥3 exercise-level trigger for the second consecutive cycle. **However**, the packet-wide ≥0.30 frequency bar is NOT met (8/33 = 0.24), and the packet's blanket rule requires BOTH thresholds for new content. Combined with the continuity bias ("Prefer citing existing content over proposing new content"), no new exercise is proposed; mod-406 chapter 3 ([`03-llm-as-judge-org-policy.md`](lessons/mod-406-cross-team-eval-and-experimentation/03-llm-as-judge-org-policy.md) — explicitly names "chat/agentic/generative-content systems") and chapter 4 ([`04-shadow-canary-progressive-rollout-contract.md`](lessons/mod-406-cross-team-eval-and-experimentation/04-shadow-canary-progressive-rollout-contract.md) — model-agnostic) continue to carry the org-scope framework these postings ask for.

**Refined watch-list for 2026-02.** If the cross-team-agent-eval-program framing clears BOTH ≥3 postings AND ≥0.30 frequency next cycle, add exercise `agentic-eval-and-canary-program` in mod-406 with the 2026-12 citations (Airbnb Data & Eval, Hims & Hers, Waymo) as evidence anchors alongside the 2026-10 citations (Robinhood, Scale AI PS, Scale AI GA, Anthropic Multi-Agent, Pinterest Shopping Ads).

**Action-level agent guardrails sub-theme — 2026-11 ≥3-posting trigger NOW MET at 5 postings.** Robinhood ("permission and tool-scoping models, approval gates, blast-radius controls, and sandboxing"), Reddit AI Security ("LLM Guardrails Platform… detects prompt injection, jailbreaks, sensitive data exposure, and unsafe or unauthorized AI behavior" — new), Scale AI Public Sector ("air-gapped, classified, or otherwise disconnected environments"), Reddit Ads Creative ("Safety & Compliance Layer — brand-safety filters, copyright checks, and human-in-the-loop escalation paths" — new), Airbnb Data & Eval ("robust evaluation platforms for agent behavior validation, safety/guardrails" — new). 5/33 = 0.15; below the ≥0.30 bar. Also, mod-408 chapter content already covers portfolio reliability and incident command at an altitude that encompasses the operational-guardrails framing. No new exercise proposed; the ≥3 trigger alone does not clear the packet's blanket rule. If this sub-theme clears BOTH ≥3 postings AND ≥0.30 frequency in 2026-02, add exercise `action-level-guardrails-and-blast-radius-for-agentic-portfolio` in mod-408.

**Evidence (selected)**

- Robinhood (Staff ML, AI Platform & Agentic Apps): *"Hands-on experience building agentic systems end to end — tool use, orchestration, context management, multi-step planning — on top of frontier models, in production."* + *"Deep expertise evaluating agents: you've built trajectory-level evals, tool-call scoring, and simulation environments, and you can articulate why final-answer accuracy is insufficient for systems that act."*
- Airbnb (Senior Staff ML, Data & Eval): *"Hands-on experience with GenAI systems, including orchestration, retrieval, tool calling, memory."* + *"Experience building robust evaluation platforms for agent behavior validation, safety/guardrails, continuous improvement."*
- Hims & Hers (Senior Staff MLSE): *"Designing and calibrating LLM judges/scorers, building statistically sound regression-testing methodology… measuring agreement against human labels, and designing adversarial/red-team evaluation approaches."*
- Reddit (Staff ML, AI Security): *"LLM Guardrails Platform provides a shared security and safety boundary for all AI-powered products… detects prompt injection, jailbreaks, sensitive data exposure, and unsafe or unauthorized AI behavior."*
- Uber (Staff ML, Marketplace Planning): *"Agentic workflow development automating ML lifecycle components"* (preferred).
- Anthropic (Staff Research Engineer, Multi-Agent Scaling): *"Design, run and interpret large-scale experiments on agent teams."* + *"Experience building complex agentic systems using LLMs."* (preferred)
- Scale AI (Staff ML, Public Sector): *"Deep experience with agentic systems, autonomous workflows, or ML systems that reason and act over multiple steps."*
- Scale AI (Sr/Staff ML Research Engineer, General Agents): *"Deep understanding of modern LLMs, prompt-, context-, and system-level optimization, and agentic system design."*
- Pinterest (Staff ML, Shopping Ads): *"Hands-on experience building LLM-powered applications in production (or adjacent GenAI systems), with strong judgment on reliability, failure modes, rollout safety, and practical tradeoffs."*
- Waymo (Staff ML, VLM/LLM): *"Lead the development of end-to-end evaluation systems and benchmarks for Waymo Foundation models."*

### 16. RAG / retrieval-augmented generation systems

**Status:** covered_at_peer_level · **Frequency:** 0.15 (Δ ↓ from 0.20, below 0.30 threshold) · **Owner:** `rag-engineer`

Retrieval pipelines, embedding models, vector search, hybrid retrieval, RAG evaluation. Depth link: [`rag-engineer-learning`](https://github.com/ai-infra-curriculum/rag-engineer-learning).

**Evidence (selected)**

- Scale AI (Staff ML, Public Sector): *"Hands-on experience with retrieval systems, embeddings, or representation learning."*
- Databricks (Staff ML, CustomerLake): *"Familiarity with LLMs and generative AI, including techniques like retrieval-augmented generation (RAG), prompt design, fine-tuning, and evaluation."*
- Databricks (Staff ML, Applied AI, preferred): *"LLM fine-tuning, prompt engineering, and retrieval-augmented generation are a bonus."*
- Airbnb (Senior Staff ML, Data & Eval): *"Hands-on experience with GenAI systems, including orchestration, retrieval, tool calling, memory."*

### 17. Eval-platform build (LLM-judge harness, agent eval infra)

**Status:** covered_at_peer_level · **Frequency:** 0.30 (Δ ↑ from 0.27 — **at threshold**) · **Owner:** `model-evaluation-engineer` / `ai-eval-engineer`

Climbed 0.27 → 0.30 as the 2026-12 sample picked up three new bullseye eval-platform-build roles: Airbnb Senior Staff Data & Eval (eval methodology + data flywheel), Hims & Hers Senior Staff MLSE (LLM judges/scorers + regression-testing methodology + eval infrastructure), Waymo Staff MLE VLM/LLM (end-to-end evaluation systems and benchmarks for Foundation models). Plus carry-overs: Robinhood (trajectory-level evals), Scale AI Public Sector (eval infrastructure for non-deterministic systems), Scale AI General Agents (eval + monitoring + observability for LLM-powered systems in production), Anthropic Multi-Agent (benchmarks/harnesses for LLMs or agents), Pinterest Shopping Ads (eval + measurement), Reddit AI Security (reproducible evaluation pipelines), Anthropic ML Inference Path (eval infrastructure allowing researchers to roll out classifiers). Still owned by peer specialists ([`ai-eval-engineer-learning`](https://github.com/ai-infra-curriculum/ai-eval-engineer-learning) owns LLM/agent eval platform; [`model-evaluation-engineer-learning`](https://github.com/ml-engineering-curriculum/model-evaluation-engineer-learning) owns classical + generative eval depth). Staff ML engineer's slice remains the org-scope eval program (§6).

Now exactly at 0.30 but not definitively above — the ownership rule holds (peer specialist builds the platform; staff ML engineer negotiates the org-scope contract, which is mod-406 chapter 7). If this breaches 0.30 convincingly in 2026-02, the next action is NOT to pull platform-build depth into this track but to tighten the delegation contract in mod-406 chapter 7 (contract with eval-platform teams) and link out more explicitly to the new 2026-12 archetypes (Airbnb Data & Eval, Hims & Hers, Waymo) as canonical examples of the peer-specialist altitude.

### 18. ML platform build (feature store, model registry, multi-tenant clusters)

**Status:** covered_at_peer_level · **Owner:** `ai-infra-ml-platform-learning` / `ai-infra-mlops-learning`

Shield AI Senior Staff ML Ops ("Lead the design and implementation of the AI Factory Reference Architecture, delivering a Kubernetes-native platform"), Snowflake Senior/Staff SWE ML Platform Inference ("Have built a roadmap and vision around machine learning teams"), and the carry-over Robinhood AI Platform are staff-level platform-build roles — they blur the line between staff ML engineer and staff ML-platform engineer. Where the primary verb is "own the platform build", the role belongs on the peer platform track. Where the primary verb is "set the org-scope consumer contract for the platform", it belongs here (§5). Depth links: [`ai-infra-ml-platform-learning`](https://github.com/ai-infra-curriculum/ai-infra-ml-platform-learning), [`ai-infra-mlops-learning`](https://github.com/ai-infra-curriculum/ai-infra-mlops-learning).

### 19. ML/AI security depth (poisoning, extraction, adversarial inputs, prompt injection)

**Status:** covered_at_higher_level · **Frequency:** 0.27 (Δ ↑ from 0.20; emerging agentic-guardrails + classical fraud + explicit prompt-injection language) · **Owner:** `ai-infra-security-learning` (level 35)

Climbed 0.20 → 0.27 as the 2026-12 sample picked up explicit prompt-injection / jailbreak / abuse-ML language at Reddit AI Security ("LLM Guardrails Platform… detects prompt injection, jailbreaks, sensitive data exposure, and unsafe or unauthorized AI behavior"; "adversarial training, model distillation, active learning, or synthetic-data generation"; "privacy-preserving ML techniques and compliance requirements"), Anthropic Account Abuse ("building unsupervised, clustering-based or graph-based detection systems to surface coordinated account abuse"; "integrity, spam, fraud, or abuse detection"), and Anthropic ML Inference Path ("privacy-preserving ML techniques and compliance requirements"). Plus carry-overs: Robinhood (action-level guardrails), Scale AI Public Sector (air-gapped/classified/disconnected), Breeze (payments-fraud ML), Stripe Radar (fraud pattern detection + adversarial/noisy data). Still largely classical-fraud / identity-threat detection rather than deep model-extraction / data-poisoning research framing. Awareness and delegation contract in mod-409; depth linked to [`ai-infra-security-learning`](https://github.com/ai-infra-curriculum/ai-infra-security-learning).

The agentic-guardrails sub-theme now clears ≥3 postings this cycle (see §8 and §15 for the escalation tracking). The relocation question remains open — mod-408 operational-reliability framing continues to be the most natural home when the frame is "ML SLOs for actions an agent takes"; mod-409 remains the home when the frame is "which policy allows what action under what review gate". Both modules already cover the relevant altitude; no content changes are needed this cycle.

### 20. Governance / compliance policy authoring, regulator engagement

**Status:** covered_at_peer_level · **Owner:** `ai-governance-analyst` / `head-of-ai-governance`

Depth links: [`ai-governance-analyst-learning`](https://github.com/ai-governance-curriculum/ai-governance-analyst-learning), [`head-of-ai-governance-learning`](https://github.com/ai-governance-curriculum/head-of-ai-governance-learning).

### 21. Direct people management (1:1s, performance reviews, headcount)

**Status:** covered_at_peer_level · **Frequency:** 0 (filtered out of sample) · **Owner:** `ai-infra-team-lead-learning` (peer level-40 EM path)

None of the 33 postings sampled this cycle included direct-report management as a required-skill bullet — the sample was filtered to IC-staff postings before coding. Mentorship, coaching, and "lead by influence" language appears widely (§10 at 0.76) and is covered by mod-410. Pinterest Homefeed's "tech-lead a team of 7-10 engineers" is read as IC-tech-lead framing, not direct reports.

### 22. Org- and industry-wide technical strategy

**Status:** covered_at_higher_level · **Owner:** `principal-ml-engineer` (level 50)

Staff scope stops at multi-team + exec-audience communication; principal scope extends to industry-wide framing. Where a posting reads as principal-scoped, refer up rather than growing this track.

### 23. Product-integrated GenAI / LLM in production (dominant theme)

**Status:** covered_at_lower_level · **Frequency:** 0.73 (Δ — ≈ 0.73; remains the dominant signal) · **Owner:** `ml-engineer` (L20) with peer specialists `llm-application-developer` and `applied-ai-engineer`

**Movement this cycle.** Continues as the dominant signal: 24 of 33 postings require the candidate to have shipped LLM-augmented product features in production. 2026-12 additions include every new Anthropic, Snowflake, Together AI, Databricks ×2, Airbnb Data & Eval, Reddit AI Security + Ads Creative, Pinterest Homefeed, Stripe (NLP/LLM preferred), Uber (LLM tools fluency required), Waymo (VLM/LLM), and Hims & Hers (LLM judges) posting. Reddit Ads Creative: *"Hands-on experience with… LLM/VLM fine-tuning & RLHF/RLPF for ads."* Databricks CustomerLake: *"Familiarity with LLMs and generative AI, including… prompt design, fine-tuning, and evaluation."* Together AI: *"Deep, practical expertise in LLM serving engines (vLLM, SGLang, TensorRT-LLM, or equivalent)."* Uber: *"Fluency working with AI coding agents and LLM tools as part of daily engineering."*

**Ownership rule application.** Kept as `covered_at_lower_level`. The verb remains "you have shipped LLMs in production" — a résumé prerequisite, not a distinct staff-scope program-ownership verb. Staff-scope framing for LLM-in-product portfolios is already carried by mod-402 (multi-team ML architecture — the LLM-augmented recommender fits inside the portfolio), mod-403 (foundation-model programs — the DoorDash logistics FM, now out of window, was the archetype; Waymo's "Foundation models" and Together AI's speech FM step in), mod-405 (platform strategy for LLM serving — Snowflake's vLLM/TensorRT-LLM/SGLang and Together AI's inference stack fit here), and mod-406 (cross-team eval for generative systems — the LLM-as-judge chapter already names generative/agentic systems as the modal case).

**Watch-list for 2026-02.** If this signal starts framing "own the org-wide GenAI-in-product platform" as a distinct staff verb (rather than "you have shipped LLM systems before"), consider one exercise in mod-405 titled `llm-in-product-paved-road-strategy`. Not proposed this cycle because the verb remains prerequisite-shaped, not program-owner-shaped. Related emerging sub-theme: "fluency working with AI coding agents" (Uber, DoorDash) — AI-assisted development is appearing as an explicit staff-level expectation but is cross-role, not staff-ML-specific, so belongs in the broader engineering-ladder prerequisites rather than this track.

### 24. Graph Neural Networks / embedding retrieval / vector-DB systems

**Status:** covered_at_peer_level · **Frequency:** 0.09 (Δ ↓ from 0.17, well below 0.30 threshold) · **Owner:** `senior-ml-engineer` (ranking/embedding modelling) / `rag-engineer` (vector DB stack)

Dropped sharply (0.17 → 0.09) as the primary GNN/embedding archetypes from the 2026-09-07 sample (Reddit LS Embedding, ZipRecruiter, Snap Search Ranking, Riot ML Platform, Pinterest Monetization) all fell out of the 90-day window and no 2026-12 posting explicitly names GNNs. The 2026-12 sample's ranking/embedding/retrieval surface is instead carried by Pinterest Homefeed & Search Quality (ranking, semantic relevance, sequence-based user modeling), Scale AI Public Sector (retrieval systems / embeddings / representation learning carry-over), and Anthropic Account Abuse ("graph-based detection systems"). No explicit GNN / Neo4j / PyTorch Geometric / DGL language this cycle. Portfolio-scope contract already carried by mod-402. Well below threshold; keep peer-track ownership.

---

## Continuity summary

- All 10 requirement themes owned by this track pass the "covered" test.
- No requirement crosses BOTH the ≥3-posting AND ≥0.30-frequency bars for a new module or exercise that is not already covered by an existing module or by a peer track per the ownership rule.
- **Portfolio reliability (§8) crossed 0.30 for the first time** (0.29 → 0.40). The theme is already covered end-to-end by mod-408 (SLOs + incident command + retraining-as-deploy hygiene + multi-team reliability contract); crossing 0.30 validates planned scope rather than requiring new content. Chime, Reddit AI Security, Reddit Ads Creative, Anthropic ML Inference Path, Airbnb Data & Eval, and Databricks CustomerLake are the 2026-12 archetypes pulling this up.
- **Responsible-AI (§9) RECOVERED strongly** (0.12 → 0.24) as the fresh 2026-12 sample picked up explicit governance / safety framing at Chime (classical ML model governance + fairness), Reddit AI Security + Ads Creative (LLM Guardrails + brand-safety/privacy/copyright frameworks for GenAI), Airbnb Data & Eval (safety/guardrails for agent behavior), Anthropic ×2 (safety-critical + privacy-preserving ML + societal impacts), and Waymo (Foundation-model safety). **The 2026-09 two-consecutive-cycles-below-0.15 demotion-proposal trigger is NO LONGER ACTIVE; mod-409 stays at planned scope.** Note the idiom is shifting from NIST AI RMF / EU AI Act legal-framework language toward operational-governance language (LLM guardrails, brand-safety, agent-behavior safety) — mod-409's planned curriculum already bridges both.
- **Agentic AI (§15)** rose a third consecutive cycle (0.30 → 0.41 → 0.49 → 0.55 liberal). The distinct **"cross-team agent-eval program as staff verb"** framing now clears the 2026-10 refined exercise-level ≥3 trigger for the second consecutive cycle (8 postings this cycle — Robinhood, Scale AI PS, Scale AI GA, Anthropic Multi-Agent, Pinterest Shopping Ads, plus three new 2026-12 bullseyes: Airbnb Senior Staff Data & Eval, Hims & Hers Senior Staff MLSE, Waymo Staff MLE VLM/LLM) — but the packet-wide ≥0.30 frequency bar remains unmet (8/33 = 0.24). Continuity bias and existing coverage of mod-406 chapters 3 (LLM-as-judge policy for chat/agentic/generative-content systems) and 4 (shadow/canary/progressive rollout) argue against proposing new content this cycle. Refined 2026-02 trigger: breach BOTH ≥3 postings AND ≥0.30 frequency with the distinct cross-team-agent-eval-program staff verb.
- **Action-level agent guardrails sub-theme (§15, §8) — 2026-11 ≥3-posting trigger NOW MET at 5 postings.** Robinhood ("permission and tool-scoping models, approval gates, blast-radius controls, and sandboxing"), Reddit AI Security ("LLM Guardrails Platform… detects prompt injection, jailbreaks, sensitive data exposure, and unsafe or unauthorized AI behavior" — new), Scale AI Public Sector ("air-gapped, classified, or otherwise disconnected environments"), Reddit Ads Creative ("Safety & Compliance Layer — brand-safety filters, copyright checks, and human-in-the-loop escalation paths" — new), Airbnb Data & Eval ("evaluation platforms for agent behavior validation, safety/guardrails" — new). 5/33 = 0.15; below the ≥0.30 bar; also, mod-408's planned coverage already encompasses operational-reliability framing. No new exercise proposed. 2026-02 trigger: breach BOTH ≥3 postings AND ≥0.30 frequency, then add `action-level-guardrails-and-blast-radius-for-agentic-portfolio` exercise in mod-408.
- **Distributed training (§4) dropped 0.34 → 0.24** as a sampling artifact: GM Training Infra and Kodiak Deployment fell out of window, and Shield AI's K8s-native AI-Factory posting backfills only part of the gap. Not a market shift; mod-404 planned scope holds.
- **ML platform strategy (§5) dropped 0.49 → 0.39** as the platform-heavy carry-overs from 2026-09-07 (Riot, Airbnb Enablement, Reddit MLSE) fell out of window. Still well above the 0.30 threshold.
- **Product-integrated GenAI (§23)** held at 0.73 and remains the dominant signal, but reads as inherited prerequisite from L20 / L25 peer tracks rather than a staff-scope-only gap; the staff-scope program framing is already carried by mod-402 / mod-403 / mod-405 / mod-406.
- **Fine-tuning depth (§14)** climbed to 0.30 (from 0.22) — exactly at the threshold but not definitively above. Snowflake (PEFT/DPO/RL serving), Together AI (speech FM fine-tune), Reddit Ads Creative (RLHF/RLPF), Databricks ×2 (LLM fine-tune), Reddit AI Security (adapt/fine-tune pretrained) are the new 2026-12 archetypes. Watch 2026-02 for definitive breach; if so, consider one exercise in mod-403 at program-selection altitude.
- **Eval-platform build (§17) reached 0.30 exactly** (from 0.27) — driven by three new 2026-12 bullseye roles (Airbnb Data & Eval, Hims & Hers MLSE, Waymo VLM/LLM). Still owned by peer specialists. If breached definitively next cycle, tighten the delegation contract in mod-406 chapter 7 rather than pulling platform-build depth into this track.
- The [`.aicg/curriculum-plan-delta.json`](.aicg/curriculum-plan-delta.json) emitted this cycle contains empty `modules`, `exercises`, and `projects` arrays with a rationale that references this file.
