---
title: "Robust-GCD"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 75
published: "2026-11-17T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.18673"
tags: ["Robust-GCD", "类别发现", "图像退化"]
---

# Robust-GCD

形式化退化广义类别发现D-GCD并提出Robust-GCD，在五个数据集上恢复SimGCD退化损失的43-96%。

[阅读原文](https://arxiv.org/abs/2611.18673)

## 内容

arXiv:2611.18673v1 Announce Type: new
Abstract: Generalized Category Discovery (GCD) classifies an unlabeled pool that contains both known and novel classes, given labels for the known classes only. Existing GCD methods assume that every un- labeled image is clean, but unlabeled data collected in the wild is often degraded by blur, sensor noise and compression artifacts. We formalize the setting in which an unknown fraction of the unlabeled pool is corrupted by an unknown operator as Degraded Generalized Category Discovery (D-GCD). To tackle it, we propose Robust-GCD, a framework that estimates the corruption directly from the unlabeled pool and uses the estimate to build labeled anchors for known classes and pseudo-anchors for novel classes inside the corrupted region of feature space. A trust curriculum controls how much the unlabeled pool is trusted while the anchors take hold, and a paired alignment loss keeps a clean image and its corrupted twin close in feature space. Across five datasets and multiple corruption families, Robust-GCD recovers between 43% and 96% of the All accuracy that SimGCD loses under contamination, and more than 60% on four of the five datasets, with the largest gains on the corrupted images themselves.
