---
title: "DRIC-Agent: Drift-Controlled Visual Benchmark Construction from Sparse Specifications"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 78
published: "2026-12-02T13:00:00+08:00"
link: "https://arxiv.org/abs/2610.08106"
tags: ["DRIC-Agent", "视觉基准构建", "多智能体"]
---

# DRIC-Agent: Drift-Controlled Visual Benchmark Construction from Sparse Specifications

提出漂移可控的多智能体视觉基准构建框架DRIC-Agent，目标保真度73.7%高于直接构建的47.4%。

[阅读原文](https://arxiv.org/abs/2610.08106)

## 内容

arXiv:2610.08106v2 Announce Type: replace
Abstract: As multimodal models evolve, existing visual benchmarks may not adequately assess newly identified capability gaps, creating a need for new, targeted benchmarks. When these benchmarks are constructed automatically, however, the generated images and questions may fail to test the intended capability. To address this diagnostic drift, we introduce DRIC-Agent, a multi-agent framework for DRIft-Controlled visual benchmark construction from sparse specifications. Its core is an adaptive controller that diagnoses failures against the original specification to select the level and scope of correction across generated content, evaluators, and derived requirements. Requirement revisions are reviewed against the originally specified capability and difficulty. Under unchanged requirements and evaluators, data repairs are accepted only when they resolve failed checks without introducing new failures. Following a requirement or evaluator revision, the controller re-evaluates the current data to establish a new validation baseline, distinguishing content improvement from changes in assessment. The 15 evaluated MLLMs achieve accuracies ranging from 55.5% to 91.0%. Complete target fidelity is 73.7% versus 47.4% for direct construction. Human evaluation achieves 86.0% answer validity, 83.5% diagnostic target preservation, and 99.6% visual judgment necessity, supporting the effectiveness of DRIC-Agent in constructing diagnostically faithful visual benchmarks.
