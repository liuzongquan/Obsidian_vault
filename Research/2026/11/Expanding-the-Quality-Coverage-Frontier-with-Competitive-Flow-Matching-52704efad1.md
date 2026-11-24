---
title: "Expanding the Quality-Coverage Frontier with Competitive Flow Matching"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 80
published: "2026-11-24T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.07055"
tags: ["Competitive Flow Matching", "覆盖-质量", "辅助条件缩放"]
---

# Expanding the Quality-Coverage Frontier with Competitive Flow Matching

用随机低维码与赢者通吃目标建模中间态多模态，配合辅助条件缩放改进流匹配的质量-覆盖前沿。

[阅读原文](https://arxiv.org/abs/2611.07055)

## 内容

arXiv:2611.07055v2 Announce Type: replace
Abstract: Flow matching (FM) generators often face a quality-coverage tradeoff. Inference-time techniques such as classifier-free guidance raise quality, but at the cost of coverage. We revisit a basic property of FM -- an intermediate noisy image corresponds to multiple valid targets, which is collapsed into a single mean velocity by design. This can cover multiple modes of the distribution under ideal conditions, but is it optimal in practice? We instead investigate if directly modeling the modes of intermediate states better covers the modes of the full distribution. To do so, we augment the predictor with a randomly drawn low-dimensional code $z$, sampling $K$ candidate velocities for each training sample. We then apply the loss only to the best-matching candidate. This winner-take-all objective enables different codes to specialize and collectively cover different modes. Furthermore, this term naturally enables a new form of guidance, auxiliary conditioning scaling, which complements traditional guidance methods. Together, these two guidance mechanisms show that our method substantially improves the quality--coverage frontier. We validate on ImageNet-256, using two different testbeds, SiT and RAEv2. Given less than 3% of the original SiT pretraining compute for post-training, at the 67% Recall point, our method reduces $\mathrm{FD}\_{r,6}$ from 19.22 to 5.91. On RAEv2, at the 70% Recall point, it reduces $\mathrm{FD}\_{r,6}$ from 16.83 to 3.18.
