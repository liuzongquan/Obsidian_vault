---
title: "FVScore: Specification-Driven Neuro-Symbolic Video Evaluation"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 80
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.22673"
tags: ["FVScore", "视频评测", "神经符号"]
---

# FVScore: Specification-Driven Neuro-Symbolic Video Evaluation

提出神经符号视频评测框架FVScore，将提示编译为命题并用软时序算子验证，与人工判断相关性更高。

[阅读原文](https://arxiv.org/abs/2611.22673)

## 内容

arXiv:2611.22673v2 Announce Type: replace-cross
Abstract: We introduce Faithfulness Video Score (FVSCORE), a neuro-symbolic framework for specification-driven video generation evaluation. Existing evaluators rely on holistic MLLM judgments or vision-language metrics, yet aligning their scores with human judgments and tracing them to specific temporal violations remain open challenges. FVSCORE addresses these limitations by compiling each video into explicit propositions capturing prompt requirements and implicit propositions capturing unstated physical, temporal, and cross-modal constraints. It grounds each proposition using specialized perceptual tools and evaluates the resulting confidence traces with soft temporal operators inspired by Linear Temporal Logic. A Perception-Aware Calibration step then aligns verification with human perception by retaining only perceptually significant violations before producing a timestamp- and evidence-grounded report. We conduct extensive experiments across public and complex multi-event benchmarks with the strongest video models to date, demonstrating that FVSCORE outperforms holistic and agent-based evaluators in human correlation while providing highly accurate and interpretable feedback.
