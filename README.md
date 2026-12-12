# Awesome Surgical Video Agents

![Awesome Surgical Video Agents](https://img.shields.io/badge/Awesome-Surgical%20Video%20Agents-ff69b4)

A curated list of papers, code, and benchmarks for agents that actively inspect surgical video.

[Offline and intraoperative agents](#1-offline-and-intraoperative-agents) · [Streaming agents](#2-streaming-agents) · [Benchmarks](#3-benchmarks) · [Related Work](#4-related-work)

## Scope

We include systems that decide what evidence to acquire from surgical video, invoke specialized tools, or coordinate multiple evidence-gathering steps. We distinguish **offline** access to pre-recorded evidence, **intraoperative** use cases without a verified causal streaming protocol, and **streaming** evaluation where future frames are unavailable. Single-pass VQA and passive video understanding belong in Related Work, not in the agent tables.

**Link** lists GitHub repositories, datasets, or project pages separately. `—` means no link was verified.

## 1. Offline and intraoperative agents

| Short name | Title | Source | Video access / actions | Link | Paper |
|---|---|---|---|---|---|
| MedScope | Incentivizing “Think with Videos” for Clinical Reasoning via Coarse-to-Fine Tool Calling | arXiv, 2026 | Iterative coarse-to-fine tool calls to locate and verify evidence in long clinical procedures; workflow generalizes beyond surgery. Implementation release pending on the project repository. | [💻 GitHub](https://github.com/SII-WenjieLisjtu/MedScope) | [\[Paper\]](https://arxiv.org/abs/2602.13332) |
| SurgEye | Instruction Tuning-Free Perception-Reasoning Framework for Surgical Scene Understanding | arXiv, 2026 | Calls perception specialists and queries temporal memory for evidence | — | [\[Paper\]](https://arxiv.org/abs/2611.04012) |
| MedClaw | Heuristic Agent Harness for Long-Horizon Surgical Video Reasoning | arXiv, 2026 | Offline neurosurgery review; orchestrates frame inspection and cropping through visual workers | [🌐 Project](https://fyycs.github.io/medclaw/) | [\[Paper\]](https://arxiv.org/abs/2608.14015) |
| Surg4D | A 4D Representation for Training-Free Agentic Reasoning from Monocular Laparoscopic Video | arXiv, 2026 | Offline laparoscopic reasoning using tools over explicit spatial and temporal representations | [🌐 Project](https://tum-ai.github.io/surg4d/) | [\[Paper\]](https://arxiv.org/abs/2604.00867) |
| SurgRAW | Multi-Agent Workflow with Chain-of-Thought Reasoning for Surgical Intelligence | IEEE RA-L, 2026 | Coordinates specialized reasoning agents over robotic surgical video and knowledge | [💻 GitHub](https://github.com/jinlab-imvr/SurgRAW) | [\[Paper\]](https://arxiv.org/abs/2503.10265) |
| SurgicalVLM-Agent | Towards an Interactive AI Co-Pilot for Pituitary Surgery | arXiv, 2025 | Intraoperative co-pilot; plans and delegates tasks including anatomical analysis and surgical VQA. No causal streaming claim here. | — | [\[Paper\]](https://arxiv.org/abs/2503.09474) |
| CSAP-Assist | Instrument-Agent Dialogue Empowered Vision-Language Models for Collaborative Surgical Action Planning | MICCAI, 2025 | Surgical planning from visual observations and history; central and instrument agents refine a proposed plan. Not a video-search QA agent. | [💻 GitHub](https://github.com/einnullnull/Collaborative-Surgical-Action-Planning-Assist) | [\[Paper\]](https://papers.miccai.org/miccai-2025/0199-Paper0427.html) |

## 2. Streaming agents

| Short name | Title | Source | Video access / actions | Link | Paper |
|---|---|---|---|---|---|
| SurgStream | A Workflow-Anchored Proactive Streaming Framework and Benchmark for Real-Time Surgical Video Understanding | arXiv, 2026 | Writes workflow memory and decides whether to answer or alert; at inference the visual window ends at the current frame (§2). | — | [\[Paper\]](https://arxiv.org/html/2611.01982v1) |
| SurgStreamer | Proactive, Request-Driven Monitoring of Surgical Video Streams with Structured State and a Reusable Reasoning Layer | arXiv, 2026 | Compiles monitoring requests, keeps an event log, and emits alerts using only frames observed by decision time (§3.1). | — | [\[Paper\]](https://arxiv.org/html/2610.21895v1) |

## 3. Benchmarks

| Short name | Title | Source | What it evaluates | Link | Paper |
|---|---|---|---|---|---|
| MedVidBench-v2 | Evidence-Aligned Benchmarking and Learning for Medical Video Language Models | arXiv, 2026 | Surgical and clinical grounding benchmark with blind-window and unseen-hospital evaluation. | — | [\[Paper\]](https://arxiv.org/abs/2611.34465) |
| SurgCBVR | A Multi-Domain Benchmark for Content-Based Surgical Video-to-Video Retrieval | arXiv, 2026 | Evaluates clip-to-clip retrieval within and across surgical video datasets; retrieval component benchmark, not an end-to-end agent benchmark. | — | [\[Paper\]](https://arxiv.org/abs/2611.23347) |
| SurgStream-Bench | A Workflow-Anchored Proactive Streaming Framework and Benchmark for Real-Time Surgical Video Understanding | arXiv, 2026 | Cholecystectomy streaming suite covering live perception, memory, proactive QA and alerts. | — | [\[Paper\]](https://arxiv.org/abs/2611.01982) |
| UniSurgBench | Benchmarking Surgical Video Understanding with Step-wise Reasoning and Workflow Aligned Evaluation | Findings of EMNLP, 2026 | Open-ended video QA with step-level reasoning and workflow-aligned evaluation across procedures. | — | [\[Paper\]](https://aclanthology.org/2026.findings-emnlp.1650/) |
| SurgAtlas | A Large-Scale Surgical Video-Language Dataset with 2,391 Hours of Open and Minimally Invasive Surgery | arXiv, 2026 | Video-language corpus with expert-verified QA for evaluating open and minimally invasive surgical video understanding. | [📦 Data](https://huggingface.co/datasets/filbel/SurgAtlas) | [\[Paper\]](https://arxiv.org/abs/2606.25905) |
| SUREON | A Benchmark and Vision-Language-Model for Surgical Reasoning | arXiv, 2026 | Surgical video QA on safety, rationales and forecasting; multi-agent annotation is not the evaluated inference policy. | [💻 GitHub](https://github.com/aperezr20/sureon) | [\[Paper\]](https://arxiv.org/abs/2603.06570) |
| SURGENT | A Benchmark for Tool-Using Agents on Cataract Surgical Videos | arXiv, 2026 | Tool-use trajectories, end-to-end answers and surgical reasoning on cataract videos | [💻 GitHub](https://github.com/Tajamul21/SURGENT) | [\[Paper\]](https://arxiv.org/abs/2612.06609) |
| SurgKnowBench / SurgAgentGym | Benchmarking Generalist Agents in Surgical Scene Understanding | arXiv, 2026 | Surgical model competence and whether bounded retrieval or visual grounding helps | [🌐 Project](https://vitagent.github.io/) | [\[Paper\]](https://arxiv.org/abs/2611.11437) |
| MedStreamBench | A Time-Aware Benchmark for Streaming and Proactive Medical Video Understanding | arXiv, 2026 | Timed answers, deferral and alerts under observation constraints; broader than surgery | [📦 Data](https://huggingface.co/datasets/Venn2024/MedStreamBench) | [\[Paper\]](https://arxiv.org/abs/2607.01751) |
| SurgCoTBench | SurgRAW paper | IEEE RA-L, 2026 | Stepwise reasoning across surgical workflow tasks | [💻 GitHub](https://github.com/jinlab-imvr/SurgRAW) | [\[Paper\]](https://arxiv.org/abs/2503.10265) |
| ORena SAVE FOCUS | Foreign Object Contextual Understanding for Surgery | MICCAI Challenge, 2026 | Foreign-object VQA across FRAME, SEGMENT and PROCEDURE tracks; PROCEDURE may expose the full video, so it is not inherently a causal streaming benchmark | [💻 GitHub](https://github.com/IMSY-DKFZ/orena-focus/) · [📋 Track](https://procedure.orena-focus-challenge.org/) | — |
| HMS-SurgVTG | Surgical Video Temporal Grounding | MICCAI, 2026 | Localizes multiple intervals for phases, instruments and action triplets in long surgical videos | [💻 GitHub](https://github.com/Mr-Kill/SurgicalVideoTemporalGrounding) | [\[Paper\]](https://papers.miccai.org/miccai-2026/1077-Paper4572.html) |
| SurgCoT | Advancing Spatiotemporal Reasoning in Surgical Videos through a Chain-of-Thought Benchmark | CVPR, 2026 | Tests evidence grounding and fine-grained temporal reasoning. Distinct from SurgRAW's SurgCoTBench. | [💻 GitHub](https://github.com/CVI-SZU/SurgCoT) | [\[Paper\]](https://arxiv.org/abs/2604.20319) |
| SurgVLM-Bench | SurgVLM: A Large Vision-Language Model and Systematic Evaluation Benchmark for Surgical Intelligence | arXiv, 2025 | General surgical VLM evaluation; a perception and reasoning reference, not an interactive tool-use benchmark | [💻 GitHub](https://github.com/jinlab-imvr/SurgVLM) | [\[Paper\]](https://arxiv.org/abs/2506.02555) |

## 4. Related Work

| Short name | Title | Source | Why it is useful | Link | Paper |
|---|---|---|---|---|---|
| SurgOnAir | Hierarchy-Aware Real-Time Surgical Video Commentary | MICCAI, 2026 | Causal streaming narration baseline across procedure phases, steps and actions; not a request-driven QA agent. | [💻 GitHub](https://github.com/KarolineZhy/SurgOnAir) | [\[Paper\]](https://papers.miccai.org/miccai-2026/1016-Paper1882.html) |
| ReasonCVS | Structured Reasoning Agentic Framework for Interpretable Critical View of Safety Assessment | arXiv, 2026 | Criterion-by-criterion anatomical verification for CVS; relevant specialist verifier, not a long-video search policy. | — | [\[Paper\]](https://arxiv.org/abs/2609.31524) |
| OR³ | Reasoning Text-to-Video Retrieval for Operating Room Clips via Action-Driven Digital Twins | MICCAI, 2026 | Uses action-driven scene representations to retrieve OR clips for implicit procedural or temporal queries. | — | [\[Paper\]](https://arxiv.org/abs/2606.17298) |
| SurgLQA | Scalable Long-Horizon Surgical Video Question Answering | MICCAI, 2026 | Long-duration colonoscopy question answering with a temporal modeling baseline and Colon-LQA evaluation. | [💻 GitHub](https://github.com/RascalGdd/SurgLQA) | [\[Paper\]](https://papers.miccai.org/miccai-2026/1014-Paper0680.html) |
| SurgMotion | A Video-Native Foundation Model for Universal Understanding of Surgical Videos | arXiv, 2026 | Surgical video encoder pretrained by latent motion prediction; a perception backbone rather than a tool-using agent. | [💻 GitHub](https://github.com/CAIR-HKISI/SurgMotion) | [\[Paper\]](https://arxiv.org/abs/2602.05638) |
| LLaVA-Surg | Towards Multimodal Surgical Assistant via Structured Surgical Video Learning | arXiv, 2024 | Historical surgical video instruction-following and open-ended VQA baseline. | [💻 GitHub](https://github.com/ntlm1686/LLaVA-Surg) | [\[Paper\]](https://arxiv.org/abs/2408.07981) |
| SurgTEMP | Temporal-Aware Surgical Video Question Answering with Text-guided Visual Memory | arXiv, 2026 | A temporal evidence baseline for laparoscopic cholecystectomy, not counted as an interactive agent here | [💻 GitHub](https://github.com/CAMMA-public/SurgTEMP) | [\[Paper\]](https://arxiv.org/abs/2603.29962) |
| SurgReasonSeg | Complexity-Aware Surgical Video Reasoning Segmentation with Digital Twin and Context Memory | arXiv, 2026 | Query-conditioned temporal windows and case memory for reasoning segmentation; not a general video-QA agent | — | [\[Paper\]](https://arxiv.org/abs/2610.28776) |
| SurgMLLM | Towards Unified Surgical Scene Understanding: Bridging Reasoning and Grounding via MLLMs | MICCAI, 2026 | Joint phase and action-triplet reasoning with pixel-level grounding | [💻 GitHub](https://github.com/Su-Llo/SurgMLLM) | [\[Paper\]](https://papers.miccai.org/miccai-2026/1077-Paper2568.html) |
| SurgViVQA | Temporally-Grounded Video Question Answering for Surgical Scene Understanding | arXiv, 2025 | Clip-based temporal VQA for comparing passive video encoders against active evidence acquisition | [💻 GitHub](https://github.com/madratak/SurgViVQA) | [\[Paper\]](https://arxiv.org/abs/2511.03325) |
| SurgVidLM | Towards Multi-grained Surgical Video Understanding with Large Language Model | arXiv, 2025 | Combines global procedure context and local video detail; not an explicit tool-using baseline | — | [\[Paper\]](https://arxiv.org/abs/2506.17873) |
| EndoChat | Grounded Multimodal Large Language Model for Endoscopic Surgery | Medical Image Analysis, 2025 | Grounded dialogue and perception baseline for endoscopic scenes | [💻 GitHub](https://github.com/gkw0010/EndoChat) | [\[Paper\]](https://arxiv.org/abs/2501.11347) |
| Surgical-VQLA | Transformer with Gated Vision-Language Embedding for Visual Question Localized-Answering in Robotic Surgery | ICRA, 2023 | Single-frame question answering with localized answers; perception baseline only | [💻 GitHub](https://github.com/longbai1006/Surgical-VQLA) | [\[Paper\]](https://arxiv.org/abs/2305.11692) |
| Surgical-VQA | Visual Question Answering in Surgical Scenes using Transformer | MICCAI, 2022 | Early image-level surgical VQA baseline; no active video search | [💻 GitHub](https://github.com/lalithjets/Surgical_VQA) | [\[Paper\]](https://arxiv.org/abs/2206.11053) |
