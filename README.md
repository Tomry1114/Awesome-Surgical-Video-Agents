# Awesome Surgical Video Agents

![Awesome Surgical Video Agents](https://img.shields.io/badge/Awesome-Surgical%20Video%20Agents-ff69b4)

A curated list of papers, code, and benchmarks for agents that actively inspect surgical video.

[Offline and intraoperative agents](#1-offline-and-intraoperative-agents) · [Streaming agents](#2-streaming-agents) · [Benchmarks](#3-benchmarks) · [Adjacent baselines](#4-adjacent-baselines)

## Scope

We include systems that decide what evidence to acquire from surgical video, invoke specialized tools, or coordinate multiple evidence-gathering steps. We distinguish **offline** access to pre-recorded evidence, **intraoperative** use cases without a verified causal streaming protocol, and **streaming** evaluation where future frames are unavailable. Single-pass VQA and passive video understanding belong in adjacent baselines, not in the agent tables.

**Link** lists GitHub repositories, datasets, or project pages separately. `—` means no link was verified.

## 1. Offline and intraoperative agents

| Short name | Title | Source | Video access / actions | Link | Paper |
|---|---|---|---|---|---|
| SurgEye | Instruction Tuning-Free Perception-Reasoning Framework for Surgical Scene Understanding | arXiv, 2026 | Calls perception specialists and queries temporal memory for evidence | — | [\[Paper\]](https://arxiv.org/abs/2611.04012) |
| MedClaw | Heuristic Agent Harness for Long-Horizon Surgical Video Reasoning | arXiv, 2026 | Offline neurosurgery review; orchestrates frame inspection and cropping through visual workers | [🌐 Project](https://fyycs.github.io/medclaw/) | [\[Paper\]](https://arxiv.org/abs/2608.14015) |
| Surg4D | A 4D Representation for Training-Free Agentic Reasoning from Monocular Laparoscopic Video | arXiv, 2026 | Offline laparoscopic reasoning using tools over explicit spatial and temporal representations | [🌐 Project](https://tum-ai.github.io/surg4d/) | [\[Paper\]](https://arxiv.org/abs/2604.00867) |
| SurgRAW | Multi-Agent Workflow with Chain-of-Thought Reasoning for Surgical Intelligence | IEEE RA-L, 2026 | Coordinates specialized reasoning agents over robotic surgical video and knowledge | [💻 GitHub](https://github.com/jinlab-imvr/SurgRAW) | [\[Paper\]](https://arxiv.org/abs/2503.10265) |
| SurgicalVLM-Agent | Towards an Interactive AI Co-Pilot for Pituitary Surgery | arXiv, 2025 | Intraoperative co-pilot; plans and delegates tasks including anatomical analysis and surgical VQA. No causal streaming claim here. | — | [\[Paper\]](https://arxiv.org/abs/2503.09474) |
| CSAP-Assist | Instrument-Agent Dialogue Empowered Vision-Language Models for Collaborative Surgical Action Planning | MICCAI, 2025 | Surgical planning from visual observations and history; central and instrument agents refine a proposed plan. Not a video-search QA agent. | [💻 GitHub](https://github.com/einnullnull/Collaborative-Surgical-Action-Planning-Assist) | [\[Paper\]](https://papers.miccai.org/miccai-2025/0199-Paper0427.html) |

## 2. Streaming agents

This section is reserved for methods with an explicit online protocol that limits observation to frames available at decision time. No method is listed here until that constraint is verified from a primary source.

## 3. Benchmarks

| Short name | Title | Source | What it evaluates | Link | Paper |
|---|---|---|---|---|---|
| SURGENT | A Benchmark for Tool-Using Agents on Cataract Surgical Videos | arXiv, 2026 | Tool-use trajectories, end-to-end answers and surgical reasoning on cataract videos | [💻 GitHub](https://github.com/Tajamul21/SURGENT) | [\[Paper\]](https://arxiv.org/abs/2612.06609) |
| SurgKnowBench / SurgAgentGym | Benchmarking Generalist Agents in Surgical Scene Understanding | arXiv, 2026 | Surgical model competence and whether bounded retrieval or visual grounding helps | [🌐 Project](https://vitagent.github.io/) | [\[Paper\]](https://arxiv.org/abs/2611.11437) |
| MedStreamBench | A Time-Aware Benchmark for Streaming and Proactive Medical Video Understanding | arXiv, 2026 | Timed answers, deferral and alerts under observation constraints; broader than surgery | [📦 Data](https://huggingface.co/datasets/Venn2024/MedStreamBench) | [\[Paper\]](https://arxiv.org/abs/2607.01751) |
| SurgCoTBench | SurgRAW paper | IEEE RA-L, 2026 | Stepwise reasoning across surgical workflow tasks | [💻 GitHub](https://github.com/jinlab-imvr/SurgRAW) | [\[Paper\]](https://arxiv.org/abs/2503.10265) |
| ORena SAVE FOCUS | Foreign Object Contextual Understanding for Surgery | MICCAI Challenge, 2026 | Foreign-object VQA across FRAME, SEGMENT and PROCEDURE tracks; PROCEDURE may expose the full video, so it is not inherently a causal streaming benchmark | [💻 GitHub](https://github.com/IMSY-DKFZ/orena-focus/) · [📋 Track](https://procedure.orena-focus-challenge.org/) | — |
| HMS-SurgVTG | Surgical Video Temporal Grounding | MICCAI, 2026 | Localizes multiple intervals for phases, instruments and action triplets in long surgical videos | [💻 GitHub](https://github.com/Mr-Kill/SurgicalVideoTemporalGrounding) | [\[Paper\]](https://papers.miccai.org/miccai-2026/1077-Paper4572.html) |
| SurgCoT | Advancing Spatiotemporal Reasoning in Surgical Videos through a Chain-of-Thought Benchmark | CVPR, 2026 | Tests evidence grounding and fine-grained temporal reasoning. Distinct from SurgRAW's SurgCoTBench. | [💻 GitHub](https://github.com/CVI-SZU/SurgCoT) | [\[Paper\]](https://arxiv.org/abs/2604.20319) |
| SurgVLM-Bench | SurgVLM: A Large Vision-Language Model and Systematic Evaluation Benchmark for Surgical Intelligence | arXiv, 2025 | General surgical VLM evaluation; a perception and reasoning reference, not an interactive tool-use benchmark | [💻 GitHub](https://github.com/jinlab-imvr/SurgVLM) | [\[Paper\]](https://arxiv.org/abs/2506.02555) |

## 4. Adjacent baselines

| Short name | Title | Source | Why it is useful | Link | Paper |
|---|---|---|---|---|---|
| SurgTEMP | Temporal-Aware Surgical Video Question Answering with Text-guided Visual Memory | arXiv, 2026 | A temporal evidence baseline for laparoscopic cholecystectomy, not counted as an interactive agent here | [💻 GitHub](https://github.com/CAMMA-public/SurgTEMP) | [\[Paper\]](https://arxiv.org/abs/2603.29962) |
| SurgReasonSeg | Complexity-Aware Surgical Video Reasoning Segmentation with Digital Twin and Context Memory | arXiv, 2026 | Query-conditioned temporal windows and case memory for reasoning segmentation; not a general video-QA agent | — | [\[Paper\]](https://arxiv.org/abs/2610.28776) |
| SurgMLLM | Towards Unified Surgical Scene Understanding: Bridging Reasoning and Grounding via MLLMs | MICCAI, 2026 | Joint phase and action-triplet reasoning with pixel-level grounding | [💻 GitHub](https://github.com/Su-Llo/SurgMLLM) | [\[Paper\]](https://papers.miccai.org/miccai-2026/1077-Paper2568.html) |
| SurgViVQA | Temporally-Grounded Video Question Answering for Surgical Scene Understanding | arXiv, 2025 | Clip-based temporal VQA for comparing passive video encoders against active evidence acquisition | [💻 GitHub](https://github.com/madratak/SurgViVQA) | [\[Paper\]](https://arxiv.org/abs/2511.03325) |
| SurgVidLM | Towards Multi-grained Surgical Video Understanding with Large Language Model | arXiv, 2025 | Combines global procedure context and local video detail; not an explicit tool-using baseline | — | [\[Paper\]](https://arxiv.org/abs/2506.17873) |
| EndoChat | Grounded Multimodal Large Language Model for Endoscopic Surgery | Medical Image Analysis, 2025 | Grounded dialogue and perception baseline for endoscopic scenes | [💻 GitHub](https://github.com/gkw0010/EndoChat) | [\[Paper\]](https://arxiv.org/abs/2501.11347) |
| Surgical-VQLA | Transformer with Gated Vision-Language Embedding for Visual Question Localized-Answering in Robotic Surgery | ICRA, 2023 | Single-frame question answering with localized answers; perception baseline only | [💻 GitHub](https://github.com/longbai1006/Surgical-VQLA) | [\[Paper\]](https://arxiv.org/abs/2305.11692) |
| Surgical-VQA | Visual Question Answering in Surgical Scenes using Transformer | MICCAI, 2022 | Early image-level surgical VQA baseline; no active video search | [💻 GitHub](https://github.com/lalithjets/Surgical_VQA) | [\[Paper\]](https://arxiv.org/abs/2206.11053) |

