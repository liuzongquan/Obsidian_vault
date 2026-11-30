---
title: "Jevidence: Evidence for System One Model Decisions"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 78
published: "2026-11-30T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.36493"
tags: ["Jevidence", "System One", "归因"]
---

# Jevidence: Evidence for System One Model Decisions

提出Jevidence用线性探针从注意力特征预测留一归因分数，为System One模型输出提供证据，仅增2-7%延迟。

[阅读原文](https://arxiv.org/abs/2611.36493)

## 内容

arXiv:2611.36493v1 Announce Type: cross
Abstract: System One models (such as Jev) are emerging as an effective and efficient classifier built by fine-tuning language models. Unlike language models, these models do not output text prior to classification, and as a result, inference is orders of magnitude faster than that of language models. Despite these advantages, System One models still lack important capabilities present in language models such as the ability to retrieve evidence (references) relevant for evaluating their output. In this work, we introduce Jevidence, a method to provide evidence for System One model outputs in a single forward pass. Specifically, Jevidence involves training and applying linear probe to predict Leave-One-Out (LOO) attribution scores from attention features for segments of input context. As such, Jevidence does not require any human-labels for producing evidence, adds little latency overhead (2-7%) to System One model inference, and can be readily integrated with any open-weight System One model. In an evaluation across System One models from the Gemma family and seven datasets, Jevidence outperforms nine existing baselines in accurately recovering human-annotated evidence relevant for classification while being nearly two orders of magnitude faster than the second best method. On the same benchmark, Jevidence is also competitive with the closed-development method Locate from Perplexity while being twice as fast. Lastly, we show that Jevidence is interestingly capable of identifying evidence for correct classification even when the model produced incorrect outputs. Together, these results show that Jevidence enables fast and accurate evidence retrieval for general System One models.
