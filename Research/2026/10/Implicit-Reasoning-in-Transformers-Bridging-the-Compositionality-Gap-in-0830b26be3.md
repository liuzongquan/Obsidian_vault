---
title: "Implicit Reasoning in Transformers: Bridging the Compositionality Gap in GPT-2-like Models"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 82
published: "2026-10-30T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.39016"
tags: ["组合泛化", "两跳推理", "GPT-2"]
---

# Implicit Reasoning in Transformers: Bridging the Compositionality Gap in GPT-2-like Models

在GPT-2类模型两跳推理中通过位置对齐训练分布，使ID组合能力迁移到OOD事实。

[阅读原文](https://arxiv.org/abs/2610.39016)

## 内容

arXiv:2610.39016v1 Announce Type: cross
Abstract: Compositional generalization remains a persistent limitation of transformer language models: even when a model learns to combine known facts correctly in-distribution (ID), the same compositional mechanism may fail when applied to out-of-distribution (OOD) knowledge. We investigate this compositionality gap in a controlled two-hop reasoning setting using a GPT-2-like transformer model trained from scratch. Building on prior work identifying a circuit associated with compositional generalization, we test whether the failure of OOD transfer is related to how atomic knowledge is structurally exposed during training. We modify the training distribution by presenting both ID and OOD atomic facts in a format positionally aligned with the second-hop retrieval step of the learned compositional circuit, without modifying the model architecture or adding OOD compositional supervision. Under this intervention, the model successfully transfers the learned ID compositional behaviour to held-out OOD atomic facts, closing the observed compositionality gap in the controlled setting. Our results provide evidence that the observed compositionality gap is not a fundamental architecture limitation and that it can be overcome through mechanistically informed training distribution design.
