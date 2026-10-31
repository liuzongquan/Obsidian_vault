---
title: "DeCoRL: Decomposed Consistency Reinforcement Learning for Multi-Image Composition"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 81
published: "2026-10-30T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.39265"
tags: ["DeCoRL", "多图组合", "强化学习"]
---

# DeCoRL: Decomposed Consistency Reinforcement Learning for Multi-Image Composition

提出DeCoRL将多图组合一致性分解为对象级奖励进行RL后训练，并发布DeCo-Bench。

[阅读原文](https://arxiv.org/abs/2610.39265)

## 内容

arXiv:2610.39265v1 Announce Type: cross
Abstract: Multi-image composition (MICo) is a critical yet challenging capability for large-scale image editing models, where consistency degrades rapidly as the number of reference images increases. While supervised fine-tuning (SFT) can equip models with basic MICo ability, it provides only implicit supervision on the composed image and often fails to learn reliable object-level correspondence across multiple references. We propose DeCoRL, a reinforcement-learning (RL) framework that improves MICo consistency by decomposing holistic MICo consistency into object-level consistency. DeCoRL first establishes instruction-relevant object correspondences across reference images and localizes the corresponding regions in the generated image. It then uses a VLM-based reward model trained on single-object consistency annotations to produce fine-grained, object-wise feedback, which is aggregated into a multi-object consistency reward to guide RL post-training. We further introduce DeCo-Bench, a benchmark covering compositions from 2 to 6 reference images. Experiments on DeCo-Bench and the public MICo-Bench demonstrate consistent improvements in MICo consistency.
