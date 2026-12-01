---
title: "Seeing or Guessing? An Empirical Study of Spatial Bias in Vision-Language Models via Counterfactuals"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 78
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.38120"
tags: ["空间偏差", "SpatialCF", "VLM反事实"]
---

# Seeing or Guessing? An Empirical Study of Spatial Bias in Vision-Language Models via Counterfactuals

构建配对反事实具身VQA基准，揭示视觉语言模型普遍存在先验驱动的空间偏差，监督微调缓解更可靠。

[阅读原文](https://arxiv.org/abs/2611.38120)

## 内容

arXiv:2611.38120v1 Announce Type: cross
Abstract: Spatial intelligence is essential for embodied tasks such as navigation, manipulation, and agentic interaction. Vision-Language Models (VLMs) increasingly exhibit spatial reasoning capabilities, yet priors learned from large-scale vision-language pre-training may override current visual evidence and induce systematic spatial errors. While social bias and visual hallucination have been widely studied, spatial bias remains underexplored. We define spatial bias as the systematic tendency of VLMs toward prior-aligned spatial predictions despite conflicting visual evidence. To investigate this phenomenon, we construct SpatialCF-Bench, a paired counterfactual embodied visual question answering (VQA) benchmark spanning diverse spatial tasks and bias priors, and introduce a multi-stage diagnostic framework that distinguishes counterfactual failures from prior-retention bias, language-aligned bias, and non-bias errors. We further investigate how input organization, contrastive context, background information, and visual guidance affect spatial bias, and evaluate multiple mitigation strategies. Experiments on diverse VLMs reveal widespread spatial bias that varies across model family, spatial task, prior source, and contextual conditions such as memory and visual information. Input and background configurations affect counterfactual robustness, while selective context suppression and explicit visual guidance can reduce bias. Prompt-based interventions yield limited and inconsistent gains, whereas supervised fine-tuning provides more reliable mitigation. These findings underscore the limitations of accuracy-only evaluation and the need to explicitly diagnose and mitigate spatial bias in embodied VLMs.
