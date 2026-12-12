# Awesome Surgical Video Agents

![Awesome Surgical Video Agents](https://img.shields.io/badge/Awesome-Surgical%20Video%20Agents-ff69b4)

A curated list of papers, code, and benchmarks for agents that actively inspect surgical video.

[Offline and intraoperative agents](#1-offline-and-intraoperative-agents) · [Streaming agents](#2-streaming-agents) · [Benchmarks](#3-benchmarks) · [Adjacent baselines](#4-adjacent-baselines) · [Contributing](#contributing)

## Scope

We include systems that decide what evidence to acquire from surgical video, invoke specialized tools, or coordinate multiple evidence-gathering steps. We distinguish **offline** access to pre-recorded evidence, **intraoperative** use cases without a verified causal streaming protocol, and **streaming** evaluation where future frames are unavailable. Single-pass VQA and passive video understanding belong in adjacent baselines, not in the agent tables.

**Code labels:** **Public** means a relevant implementation repository was located, not that it was reproduced; **Eval/Tools** means evaluation or tool code was located; **Project** is an author project page; **Not verified** means no accessible implementation was confirmed.

## 1. Offline and intraoperative agents

| Short name | Paper | Source | Video access / actions | Code |
|---|---|---|---|---|
| SurgEye | [Instruction Tuning-Free Perception-Reasoning Framework for Surgical Scene Understanding](https://arxiv.org/abs/2611.04012) | arXiv, 2026 | Calls perception specialists and queries temporal memory for evidence | Not verified |
| MedClaw | [Heuristic Agent Harness for Long-Horizon Surgical Video Reasoning](https://arxiv.org/abs/2608.14015) | arXiv, 2026 | Offline neurosurgery review; orchestrates frame inspection and cropping through visual workers | [Project](https://fyycs.github.io/medclaw/); implementation not verified |
| Surg4D | [A 4D Representation for Training-Free Agentic Reasoning from Monocular Laparoscopic Video](https://arxiv.org/abs/2604.00867) | arXiv, 2026 | Offline laparoscopic reasoning using tools over explicit spatial and temporal representations | [Project and author code links](https://tum-ai.github.io/surg4d/) |
| SurgRAW | [Multi-Agent Workflow with Chain-of-Thought Reasoning for Surgical Intelligence](https://arxiv.org/abs/2503.10265) | IEEE RA-L, 2026 | Coordinates specialized reasoning agents over robotic surgical video and knowledge | [Public](https://github.com/jinlab-imvr/SurgRAW) |
| SurgicalVLM-Agent | [Towards an Interactive AI Co-Pilot for Pituitary Surgery](https://arxiv.org/abs/2503.09474) | arXiv, 2025 | Intraoperative co-pilot; plans and delegates tasks including anatomical analysis and surgical VQA. No causal streaming claim here. | Not verified |

## 2. Streaming agents

This section is reserved for methods with an explicit online protocol that limits observation to frames available at decision time. No method is listed here until that constraint is verified from a primary source.

## 3. Benchmarks

| Short name | Paper | Source | What it evaluates | Code / data |
|---|---|---|---|---|
| SURGENT | [A Benchmark for Tool-Using Agents on Cataract Surgical Videos](https://arxiv.org/abs/2612.06609) | arXiv, 2026 | Tool-use trajectories, end-to-end answers and surgical reasoning on cataract videos | [Eval/Tools and data instructions](https://github.com/Tajamul21/SURGENT) |
| SurgKnowBench / SurgAgentGym | [Benchmarking Generalist Agents in Surgical Scene Understanding](https://arxiv.org/abs/2611.11437) | arXiv, 2026 | Surgical model competence and whether bounded retrieval or visual grounding helps | [Author project](https://vitagent.github.io/); implementation not verified |
| MedStreamBench | [A Time-Aware Benchmark for Streaming and Proactive Medical Video Understanding](https://arxiv.org/abs/2607.01751) | arXiv, 2026 | Timed answers, deferral and alerts under observation constraints; broader than surgery | [Dataset](https://huggingface.co/datasets/Venn2024/MedStreamBench) |
| SurgCoTBench | [SurgRAW paper](https://arxiv.org/abs/2503.10265) | IEEE RA-L, 2026 | Stepwise reasoning across surgical workflow tasks | [Author repository](https://github.com/jinlab-imvr/SurgRAW) |

## 4. Adjacent baselines

| Short name | Paper | Source | Why it is useful | Code |
|---|---|---|---|---|
| SurgTEMP | [Temporal-Aware Surgical Video Question Answering with Text-guided Visual Memory](https://arxiv.org/abs/2603.29962) | arXiv, 2026 | A temporal evidence baseline for laparoscopic cholecystectomy, not counted as an interactive agent here | [Author repository](https://github.com/CAMMA-public/SurgTEMP) |

## Contributing

Use an author paper, publisher page, or official project for each entry. Link code separately from demos, datasets, and project pages. Include the actions the method actually takes and, for streaming work, cite evidence of the no-future-frame constraint. Deduplicate conference publications, preprints, and code releases of the same work.

Layout inspired by [ADA4MIA](https://github.com/whq-xxh/ADA4MIA). Last curated: 2026-12-12.
