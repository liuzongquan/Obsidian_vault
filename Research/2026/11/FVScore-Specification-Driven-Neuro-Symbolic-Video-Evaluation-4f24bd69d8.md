---
title: "FVScore: Specification-Driven Neuro-Symbolic Video Evaluation"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 74
published: "2026-11-18T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.22673"
tags: ["FVScore", "视频生成评估", "时序逻辑"]
---

# FVScore: Specification-Driven Neuro-Symbolic Video Evaluation

提出神经符号视频评估框架FVScore，把提示要求编译为显式与隐式命题并用软时序算子核验，输出带时间戳与证据的报告。

[阅读原文](https://arxiv.org/abs/2611.22673)

## 内容

arXiv:2611.22673v1 Announce Type: cross
Abstract: We introduce Faithfulness Video Score (FVSCORE), a neuro-symbolic framework for specification-driven video generation evaluation. Existing evaluators rely on holistic MLLM judgments or vision-language metrics, yet aligning their scores with human judgments and tracing them to specific temporal violations remain open challenges. FVSCORE addresses these limitations by compiling each video into explicit propositions capturing prompt requirements and implicit propositions capturing unstated physical, temporal, and cross-modal constraints. It grounds each proposition using specialized perceptual tools and evaluates the resulting confidence traces with soft temporal operators inspired by Linear Temporal Logic. A Significance-Aware Calibration step then aligns verification with human perception by retaining only perceptually significant violations before producing a timestamp- and evidence-grounded report. We conduct extensive experiments across public and complex multi-event benchmarks with the strongest video models to date, demonstrating that FVSCORE outperforms holistic and agent-based evaluators in human correlation while providing highly accurate and interpretable feedback.
