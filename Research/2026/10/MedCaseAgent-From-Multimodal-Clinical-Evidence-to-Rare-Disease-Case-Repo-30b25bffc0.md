---
title: "MedCaseAgent: From Multimodal Clinical Evidence to Rare Disease Case Reports"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 74
published: "2026-10-27T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.32258"
tags: ["MedCaseAgent", "罕见病报告", "临床证据"]
---

# MedCaseAgent: From Multimodal Clinical Evidence to Rare Disease Case Reports

论文提出 MedCaseAgent 端到端 Agent 范式，从非结构化临床记录生成罕见病病例报告，并开源 MedCase-150K 语料与 MedCase-Bench。

[阅读原文](https://arxiv.org/abs/2610.32258)

## 内容

arXiv:2610.32258v1 Announce Type: new
Abstract: Although Large Language Models (LLMs) have demonstrated potential in clinical documentation, generating the rigorous, evidence-based reasoning required for unprecedented, atypical, and rare disease case reports remains a significant challenge. We present MedCaseAgent, an end-to-end agentic reasoning paradigm that bridges this gap by synthesizing publication-quality reports from unstructured clinical notes. MedCaseAgent leverages a hierarchical structure, integrating patient-level data mining with iterative, tool-integrated reasoning. By dynamically querying medical literature and knowledge bases, the agent maintains high clinical fidelity and assesses case novelty. The framework is inherently modular, supporting various backbone LLMs in a plug-and-play fashion. To facilitate this research, we release MedCase-150K, a large-scale multimodal clinical case-report corpus, and MedCase-Bench, a robust temporally held-out evaluation suite. We also introduce an open-source model post-trained from Qwen3.5-9B and optimized specifically for this task. Under both LLM-judged and rule-based evaluation, MedCaseAgent outperforms existing general-purpose and specialized medical LLMs and agents. Blinded expert reviews and ablations further support the system's clinical relevance and evidence grounding.
