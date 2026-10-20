---
title: "A Measurement Perspective on Benchmarking LLM-Generated Text Detectors using Item Response Theory"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 66
published: "2026-10-20T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.24972"
tags: ["IRT", "生成文本检测", "基准评估"]
---

# A Measurement Perspective on Benchmarking LLM-Generated Text Detectors using Item Response Theory

提出基于多维项目反应理论的基准框架，联合刻画文本难度区分度与14个生成文本检测器的能力画像。

[阅读原文](https://arxiv.org/abs/2610.24972)

## 内容

arXiv:2610.24972v1 Announce Type: new
Abstract: Benchmarking large language model (LLM)-generated text detectors commonly relies on aggregate detector-level metrics such as accuracy, F1 score, and AUC. Although useful for summarizing overall performance, these metrics provide limited insight into how benchmark composition shapes detector comparisons or which texts distinguish detectors with different response profiles. We propose a measurement-based benchmarking framework for jointly characterizing benchmark heterogeneity and detector behavior using multidimensional item response theory (IRT). By treating benchmark texts as measurement items and detectors as respondents, the framework estimates text-level discrimination and difficulty-location parameters alongside multidimensional detector abilities. We apply the framework to a benchmark of 32K human-written and machine-generated texts across four domains, evaluated by 14 detectors. The estimated IRT item-parameter space reveals distinct but overlapping human-machine distributions, with substantial variation across domains and text lengths. The human-machine label shows the strongest multivariate association with this space, while domain and text length further contribute to benchmark heterogeneity. Detector ability profiles reveal multidimensional and domain-dependent response patterns that are not fully reflected in aggregate performance rankings. As a practical application, clustering texts in the estimated IRT space yields a compact subset of 2,088 texts (6.5\% of the full 32K benchmark) that largely preserves the comparative detector-performance patterns observed on the full benchmark. Overall, the proposed framework provides a principled and interpretable methodology for benchmarking heterogeneous detection technologies while jointly characterizing the measurement properties of the texts used for their evaluation.
