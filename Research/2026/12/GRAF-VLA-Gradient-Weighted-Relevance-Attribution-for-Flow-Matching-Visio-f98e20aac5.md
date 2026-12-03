---
title: "GRAF-VLA: Gradient-Weighted Relevance Attribution for Flow-Matching Vision-Language-Action Models"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 75
published: "2026-12-03T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.40869"
tags: ["GRAF-VLA", "相关性归因", "流匹配VLA"]
---

# GRAF-VLA: Gradient-Weighted Relevance Attribution for Flow-Matching Vision-Language-Action Models

提出GRAF-VLA，聚合流匹配VLA模型中矩形交叉注意力等多源相关性生成归因图，并在Meta-World与LIBERO上做因果评估。

[阅读原文](https://arxiv.org/abs/2611.40869)

## 内容

arXiv:2611.40869v2 Announce Type: replace
Abstract: Vision-language-action (VLA) models increasingly combine pretrained vision-language backbones with diffusion- or flow-matching-based action decoders, whose cross-attention is rectangular and repeatedly evaluated across denoising steps. However, existing post-hoc explainability methods do not explicitly account for this structure. We introduce GRAF-VLA, which aggregates rectangular cross-attention relevance across steps, heads, and layers, combining it with self-attention relevance and Grad x Input state attribution to produce relevance maps over visual, language, and state inputs in a single backward pass. We evaluate the resulting explanations through causal interventions, using per-step action-distance measurements and adaptive closed-loop rollouts on Meta-World MT50 and LIBERO, with Evo-1 as the evaluation model. Comparisons with attention-based baselines (AGVP) and random-region controls demonstrate that GRAF-VLA identifies task-relevant input regions, consistently outperforming random controls and achieving competitive performance against AGVP across both environments. Its results further highlight the benefits of explicitly accounting for different structures of diffusion-based VLA policies. Overall, we contribute an attribution method tailored to diffusion-based VLA policies and a causal evaluation methodology for assessing their explanations.
