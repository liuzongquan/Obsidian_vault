---
title: "Physics Steering: Causal Control of Cross-Domain Concepts in a Physics Foundation Model"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 80
published: "2026-11-09T13:00:00+08:00"
link: "https://arxiv.org/abs/2511.20798"
tags: ["Physics Steering", "激活引导", "物理基础模型"]
---

# Physics Steering: Causal Control of Cross-Domain Concepts in a Physics Foundation Model

在Walrus物理基础模型中找到对应涡度、扩散的激活方向，注入后可因果调控模拟且可跨系统迁移。

[阅读原文](https://arxiv.org/abs/2511.20798)

## 内容

arXiv:2511.20798v3 Announce Type: replace-cross
Abstract: Foundation models trained on text and images have been shown to develop abstract internal features that align with human concepts and that can be directly manipulated via activation steering to alter model behaviour. Whether scientific foundation models learn similarly abstract and domain-general representations has remained an open question. Inspired by recent work identifying single directions in activation space that control complex behaviours in large language models, we show that Walrus, a large physics foundation model, learns linearly steerable representations of physical phenomena. By computing the difference between activations representing contrasting physical regimes, we identify single directions in activation space that correspond to vorticity, diffusion, and even temporal progression. We find that injecting these concept directions back into the model during inference enables fine-grained causal control: vortices can be induced or removed, diffusion enhanced or suppressed, and simulations sped up or slowed down. Moreover, directions derived from one physical system also steer the behaviour of other physical systems, suggesting that they are domain-general. These results provide early evidence that scientific foundation models can learn general representations of physical principles, and further support for the Linear Representation Hypothesis.
