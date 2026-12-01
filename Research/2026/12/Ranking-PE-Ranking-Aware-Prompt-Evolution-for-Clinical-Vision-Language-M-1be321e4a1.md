---
title: "Ranking-PE: Ranking-Aware Prompt Evolution for Clinical Vision-Language Models"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 78
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2609.40361"
tags: ["Ranking-PE", "AUROC", "提示进化"]
---

# Ranking-PE: Ranking-Aware Prompt Evolution for Clinical Vision-Language Models

提出Ranking-PE成对Pareto提示进化，以AUROC替代准确率导向，MIMIC三病种上较准确率方案提升5.8/16.2点AUROC。

[阅读原文](https://arxiv.org/abs/2609.40361)

## 内容

arXiv:2609.40361v2 Announce Type: replace-cross
Abstract: Multimodal large language models (MLLMs) are rapidly advancing clinical diagnosis, yet their adaptation pipelines remain anchored to accuracy-based objectives. Clinical data are heavily class-imbalanced: a constant-majority predictor can score above 90% accuracy while being clinically useless. We therefore evaluate diagnostic ranking using AUROC, a threshold-free measure of how well positives rank above negatives that is invariant to class balance. We focus on reflective prompt optimization in MLLMs. In accuracy-directed Pareto search, each row of the binary scores matrix represents an evaluation instance and each column a candidate prompt. Cells record per-instance correctness, so the column average is accuracy and drives candidate selection.
We introduce pair-level Pareto prompt evolution (Ranking-PE), which replaces instance-correctness rows in the scores matrix with pairwise-ordering rows. Each cell evaluates whether a candidate prompt ranks a positive example above its paired negative, making the column average equal to empirical AUROC while preserving pair-level differences between candidates. We reformulate all three layers that guide prompt evolution with the ranking objective: candidate comparison using this matrix, feedback for prompt revision, and final candidate selection - with no extra model calls and no surrogate loss. Across three diseases on MIMIC, accuracy-based prompt evolution can degrade diagnostic ranking; Ranking-PE reverses this, outperforming the accuracy-based recipe by +5.8 AUROC pp on fine-tuned Qwen3-VL-8B and +16.2 pp on MedGemma-4B. Ablations examine each design component and highlight the importance of medical domain adaptation through vision-encoder tuning or medical pretraining. Our recipe extends reflective prompt evolution from text-only data to multimodal clinical decision-making.
