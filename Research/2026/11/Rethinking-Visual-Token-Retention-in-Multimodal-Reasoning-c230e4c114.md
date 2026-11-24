---
title: "Rethinking Visual Token Retention in Multimodal Reasoning"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 83
published: "2026-11-24T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.28684"
tags: ["视觉token", "LVLM", "多模态推理"]
---

# Rethinking Visual Token Retention in Multimodal Reasoning

分析发现视觉token影响集中于生成初期和中间层，可在生成中删除59%、跨层删除11%的token而性能几乎不降。

[阅读原文](https://arxiv.org/abs/2611.28684)

## 内容

arXiv:2611.28684v1 Announce Type: new
Abstract: Autoregressive Large Vision-Language Models solve multimodal reasoning tasks by retaining hundreds or thousands of visual tokens, allowing every generated token to attend to the visual tokens at any time during the generation process. However, whether continuous access to these visual tokens is necessary remains poorly understood. In this work, we investigate how visual token influence evolves along two dimensions: generation time and transformer depth. Using long-form visual reasoning benchmarks and multiple model scales, we first analyze the attention dynamics across generation time and transformer depth. We identify a temporal and depth-wise structure in the use of visual information. Visual attention peaks during the initial generation steps and then rapidly declines as attention shifts toward previously generated reasoning tokens. Across depth, visual influence is concentrated in intermediate layers and becomes very weak in the final layers. We further verify these observations with causal intervention that removes all visual tokens across generation time and model depth. These interventions confirm that visual-token dependence in multimodal reasoning is neither temporally persistent nor uniformly distributed across transformer depth. Thus, retaining the complete visual context at every layer and decoding step may be unnecessary. Our experiments demonstrate that we can remove up to 59\% of tokens from the full input prompt across generation time and 11\% across all transformer layers, while incurring only a very small performance drop. On video benchmarks, up to 65\% of the input prompt tokens can be removed during generation without affecting performance.
