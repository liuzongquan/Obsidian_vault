---
title: "The Fault in Our Metrics: Revisiting Generative Model Evaluation with Chamfer Distance"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 80
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.40442"
tags: ["Chamfer距离", "生成评估", "解耦指标"]
---

# The Fault in Our Metrics: Revisiting Generative Model Evaluation with Chamfer Distance

提出用Chamfer距离作为解耦生成评估指标，分别度量保真度与多样性并避免离流形样本。

[阅读原文](https://arxiv.org/abs/2611.40442)

## 内容

arXiv:2611.40442v1 Announce Type: new
Abstract: Evaluation metrics decide which image generative models are judged better, yet widely used metrics are either uninformative or unreliable. Generative performance should be evaluated across two separate axes: the realism of the generated samples and their coverage of the real distribution. Most popular metrics, like FID and $\text{FD}\_{\text{DINOv2}}$, report a single symmetric score that conflates these two axes, which makes diagnosing and comparing models hard. A second family of metrics addresses this limitation by reporting along the two axes separately. We call such metrics disentangled, and they include Precision/Recall and Density/Coverage. However, we show that existing disentangled metrics approximate empirical distributions with oversized volumes, which can cause them to admit off-manifold samples. This causes these metrics to respond unreliably to simple distributional changes and image distortions. We propose Chamfer distance, an intuitive disentangled metric that directly measures cross-set nearest-neighbor distances between real and generated samples. We show that the resulting one-sided distances provide interpretable signals for fidelity and diversity, respond reliably to simple distributional changes, and remain computationally efficient.
