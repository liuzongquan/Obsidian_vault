---
title: "SARVIA: Fast-Adapting the Strong SAR Foundation Models That Are Already in Your MLLMs"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 80
published: "2026-11-18T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.22273"
tags: ["SARVIA", "SAR感知", "MLLM适配"]
---

# SARVIA: Fast-Adapting the Strong SAR Foundation Models That Are Already in Your MLLMs

发现MLLM视觉编码器可胜过专用SAR基础模型，提出600步、2 GPU小时的后预训练适配，六个SAR基准全面领先。

[阅读原文](https://arxiv.org/abs/2611.22273)

## 内容

arXiv:2611.22273v1 Announce Type: new
Abstract: Synthetic aperture radar (SAR) foundation models provide transferable representations for diverse perception tasks in all-weather Earth observation. However, their development often relies on costly large-scale SAR pretraining, raising the question of whether such extensive domain-specific pretraining is necessary. We find that modern multimodal large language models (MLLMs) already provide visual encoders that can outperform dedicated SAR foundation models as downstream initializations. This motivates a new paradigm: reuse general visual capabilities and devote domain training to brief specialization. We therefore introduce SARVIA, an adaptive post-pretraining method that specializes modern MLLMs using self-supervised visual questions with computable answers. These questions are constructed from unlabeled observations through general image tasks that capture spatial relations and SAR-specific tasks that exploit native measurements and SAR--optical correspondence. A shared answer-prediction objective jointly trains low-rank adapters across visual and language components, with loss-driven task sampling. We then export the adapted visual encoder as a standalone backbone. With 600 adaptation steps and 2 GPU-hours, SARVIA outperforms the compared foundation models on all six SAR detection and segmentation benchmarks. Compared with dedicated SAR pretraining, SARVIA reduces domain-training costs by orders of magnitude while improving visual transfer across architectures and scales. This new paradigm shifts the emphasis from repeated, costly pretraining to a reusable specialization process that can benefit from advances in open MLLMs. Dataset and code: https://github.com/zcablii/SARVIA.
