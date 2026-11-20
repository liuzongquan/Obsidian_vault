---
title: "Rubric Semantics or Numerical Priors? Auditing Scale-Direction Bias in LLM Judges"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 78
published: "2026-11-20T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.25588"
tags: ["量表方向偏差", "LLM评审", "评分锚点"]
---

# Rubric Semantics or Numerical Priors? Auditing Scale-Direction Bias in LLM Judges

提出尺度反转探针与下限归一化，揭示LLM裁判普遍违反评分语义一致性的方向偏差。

[阅读原文](https://arxiv.org/abs/2611.25588)

## 内容

arXiv:2611.25588v1 Announce Type: new
Abstract: Recent benchmark evaluations increasingly rely on Large Language Models (LLMs) as automatic judges. This paradigm assumes LLMs evaluate based on the rubric's semantic meaning rather than its numeric scale. We question this assumption by introducing semantic faithfulness: the principle that semantically equivalent rubrics must yield consistent scores. To quantify this, we propose a scale-reversal probe that inverts score anchors without altering evaluation criteria. Furthermore, we introduce floor normalization to calibrate reversal disagreement against intrinsic model variability, enabling fair cross-model comparisons. Experiments across five meta-evaluation benchmarks with seven diverse LLM judges spanning open-weight and proprietary models reveal widespread violations of semantic faithfulness, showing that raw reversal agreement alone is misleading. Finally, we demonstrate that bidirectional anchor averaging reduces dependence on any single anchor direction without compromising alignment with human judgments. Our findings emphasize that trustworthy LLM judges must reliably follow rubric semantics, not just correlate with human ratings.
