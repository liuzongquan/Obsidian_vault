---
title: "Introspective Coupling: Self-Explanation Training Tracks Behavioral Change Despite Fixed Supervision"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 79
published: "2026-11-10T13:00:00+08:00"
link: "https://arxiv.org/abs/2606.32038"
tags: ["自解释训练", "内省耦合", "行为变化"]
---

# Introspective Coupling: Self-Explanation Training Tracks Behavioral Change Despite Fixed Supervision

发现固定反事实解释监督下，模型解释仍随自身行为变化，呈现内省耦合。

[阅读原文](https://arxiv.org/abs/2606.32038)

## 内容

arXiv:2606.32038v2 Announce Type: replace-cross
Abstract: When does training language models (LMs) to generate explanations of their predictions yield faithful introspection, rather than superficial imitation? We study LMs trained to explain which features of their inputs influenced their behavior, using models' counterfactual behavior on modified inputs as supervision. Surprisingly, we find that LMs trained on fixed counterfactual explanations derived from their earlier checkpoints, or even from behaviorally similar models in different families, frequently produce explanations more faithful to their own current behaviors than to those of their training targets. This "introspective" coupling between LM explanations and behaviors occurs when training explanations remain sufficiently correlated with current behaviors over the course of training, even as behaviors themselves shift. We also show that introspective coupling tracks behavior shifts: when explanation training is provided concurrently with other post-training objectives, explanations change to match without requiring updated supervision. This phenomenon appears in multiple tasks, including sycophancy and refusal, and is robust to label noise. Overall, our results show that even fixed datasets of counterfactual explanations can provide scalable and generalizable post-training signal for introspection.
