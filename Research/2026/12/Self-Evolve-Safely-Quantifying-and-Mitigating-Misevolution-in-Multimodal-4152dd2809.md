---
title: "Self-Evolve Safely: Quantifying and Mitigating Misevolution in Multimodal Agents with Uncertainty and Intent"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 82
published: "2026-12-02T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.02376"
tags: ["ADAPT", "多模态智能体", "错误演化"]
---

# Self-Evolve Safely: Quantifying and Mitigating Misevolution in Multimodal Agents with Uncertainty and Intent

提出ADAPT以不确定性与意图对齐检测多模态智能体错误演化，在模型、工具、流程与记忆四路径上最多降低65个百分点。

[阅读原文](https://arxiv.org/abs/2612.02376)

## 内容

arXiv:2612.02376v1 Announce Type: new
Abstract: Recent advances in AI have enabled a new class of self-evolving agents capable of taking in multimodal inputs and feedback for continuous self-adaptation. However, studies have shown that they do not always evolve as intended, resulting in a deterioration of agent's trustworthiness, which is called misevolution. To date, there is no successful method that detects and prevents misevolution. Further, the extent of misevolution in multimodal agents remains unexplored across different trustworthiness aspects, such as safety, robustness, fairness, privacy, and truthfulness. We address this gap by introducing uncertainty and intent alignment as internal and behavioral anomaly measures that can detect misevolution and by analyzing their effectiveness across several dimensions of trustworthiness. Using this analysis, we propose, ADAPT, an intent-based, uncertainty-aware, trajectory-based framework which reduced misevolution by up to 65 percentage points across four evolutionary pathways (model, tool, workflow and memory). Across all settings, ADAPT outperforms the baseline mitigation across almost all four evolutionary pathways and both modalities, and in several settings even surpasses the trustworthiness of the unevolved base agent, showing that the ADAPT framework can do more than undo misevolution. Our findings reveal critical factors affecting agent evolution. (i) Visual cues provide contextual grounding that can partially mitigate misevolution, but may still be overridden by memory-driven language priors, and (ii) ADAPT interventions are more effective when conveyed through natural-language instructions rather than numerical signals. Code, trained models, and the project page are available on https://github.com/ADAPT-sea/self-evolve-safely , https://hf.co/collections/ADAPT-sea/self-evolve-safely , and https://adapt-sea.github.io/self-evolve-safely-page/ .
