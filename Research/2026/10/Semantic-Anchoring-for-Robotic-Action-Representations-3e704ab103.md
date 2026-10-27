---
title: "Semantic Anchoring for Robotic Action Representations"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 81
published: "2026-10-27T12:00:00+08:00"
link: "https://arxiv.org/abs/2607.13597"
tags: ["语义锚定", "VLA模型", "动作表示"]
---

# Semantic Anchoring for Robotic Action Representations

提出即插即用语义锚定方法，将VLA动作表示分解为共享语义与私有通道，在仿真与真实任务提升分布外泛化21.5%。

[阅读原文](https://arxiv.org/abs/2607.13597)

## 内容

arXiv:2607.13597v3 Announce Type: replace-cross
Abstract: Vision-Language-Action (VLA) models inherit rich semantic representations from pretrained Vision-Language Models, yet fine-tuning on limited robot demonstrations degrades this structure and undermines generalization. A fundamental question therefore arises: what constitutes a good action representation? Inspired by the mirror neuron theory's insight that observation and execution share an intention-level encoding, we examine whether a robot's action representations preserve the semantic structure captured by pretrained encoders. Systematic probing confirms that this structure erodes during finetuning, and that its quality synchronizes with both task success and out-of-distribution generalization. We further introduce a plug-and-play method that anchors action representations to a semantic manifold while decomposing representations into a shared semantic channel and a private channel, all discarded at inference, leaving the deployed model unchanged. Validated on different VLA backbones across simulation and real-world benchmarks, our method yields up to +18.7% on real-world in-distribution tasks and +21.5% on out-of-distribution generalization.
