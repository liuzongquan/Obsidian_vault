---
title: "Rethinking the Test-Time Prompt Tuning Objective from the Perspective of Calibration"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 77
published: "2026-12-02T13:00:00+08:00"
link: "https://arxiv.org/abs/2608.30230"
tags: ["测试时提示微调", "校准", "熵最小化"]
---

# Rethinking the Test-Time Prompt Tuning Objective from the Perspective of Calibration

指出测试时提示微调的熵最小化目标导致过度自信，提出置信度感知温度缩放的新目标改善校准。

[阅读原文](https://arxiv.org/abs/2608.30230)

## 内容

arXiv:2608.30230v3 Announce Type: replace
Abstract: Test-time prompt tuning (TPT) has emerged as a powerful paradigm, refining prompts for each test sample via entropy minimization (EM) over multiple augmented views. However, we identify a limitation in the standard EM-based adaptation: it inherently drives the model toward overconfident predictions disregarding sample-specific uncertainty, leading to significant calibration degradation. To address these limitations, we propose a new objective that replaces the conventional EM loss by aligning the original-view prediction with a target distribution derived from augmented views via cross-entropy, while adversarially incorporating the entropy of the target distribution to capture sample-specific uncertainty. Furthermore, to better construct this target distribution, we apply confidence-aware temperature scaling to each augmented-view prediction according to its confidence, sharpening confident predictions while softening uncertain ones. This formulation allows the model to increase confidence only when the target distribution is reliable, while preserving uncertainty when it reflects ambiguous or conflicting augmented-view predictions. Extensive experiments across diverse benchmarks demonstrate that our approach not only achieves state-of-the-art accuracy but also significantly improves model calibration.
