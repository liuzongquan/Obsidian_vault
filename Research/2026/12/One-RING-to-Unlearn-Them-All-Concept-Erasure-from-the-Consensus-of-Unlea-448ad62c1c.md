---
title: "One RING to Unlearn Them All: Concept Erasure from the Consensus of Unlearned Models"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 77
published: "2026-12-02T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.00112"
tags: ["RING", "概念擦除", "稀疏自编码器"]
---

# One RING to Unlearn Them All: Concept Erasure from the Consensus of Unlearned Models

提出RING，取多个已擦除模型在稀疏自编码器稀有特征上的交集做概念擦除，在FLUX.1-dev等模型上副作用更小。

[阅读原文](https://arxiv.org/abs/2612.00112)

## 内容

arXiv:2612.00112v1 Announce Type: new
Abstract: Concept erasure methods prevent generative models from producing undesired concepts, yet none of them leaves unrelated content untouched. We show that sparse autoencoders (SAEs) expose these side effects as interpretable features. Each unlearned model suppresses tens of thousands of SAE features, most of which encode generic content rather than the erased concept, and the sets of any two models overlap by at most 30% (Jaccard index). Among the features that rarely fire on generic prompts, however, those suppressed by every unlearned model are largely specific to the concept. Building on this observation, we introduce RING (Removal via INtersection-Guided suppression), a method that treats existing unlearned models as voters. RING trains an SAE on the base model, selects the rare features suppressed by every voter, and scales them by a single negative factor at inference. The same procedure applies to the UNet of SD v1.4, the flow-matching transformer FLUX.1-dev and the video model CogVideoX-5B. On FLUX.1-dev, RING leaves the fewest unsafe images on all six nudity benchmarks, including adversarial prompts. On SD v1.4 and FLUX.1-dev, its images for concept prompts stay closer to the base model than those of any voter. Beyond nudity, it achieves the best balance between erasure and specificity on SD v1.4 in object removal as well as artistic style removal. Our results show that agreement among unlearned models, when restricted to rare SAE features, can guide concept erasure with fewer side effects.
