---
title: "Coverage Hides Churn: Auditing and Preserving Conformal Decisions as VLM Label Registries Grow"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 78
published: "2026-11-10T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.07502"
tags: ["共形预测", "VLM标签", "PrefixCP"]
---

# Coverage Hides Churn: Auditing and Preserving Conformal Decisions as VLM Label Registries Grow

揭示VLM标签注册表扩张会静默改变旧类共形决策，提出生命周期审计与PrefixCP修复方案。

[阅读原文](https://arxiv.org/abs/2611.07502)

## 内容

arXiv:2611.07502v2 Announce Type: replace
Abstract: Vision-language classifiers can learn new labels from text alone, so the label lists they serve keep growing. We show that this growth silently changes conformal decisions about old labels. Common softmax-based conformal scores compare each label with an average over all labels; adding labels changes that average, and with it the score of every old label, even when the model, the image, and the old calibration data stay the same. Recalibrating after the update keeps the coverage guarantee, yet across eleven settings it changes at least one old decision on 53-90% of new images. Coverage cannot reveal this, because it checks only the true label: in five controlled settings that keep the old calibration, so that only the normalizer changes, old-class coverage moves by at most 0.01 while 60-67% of images change. We propose a lifecycle audit that measures these changes alongside coverage and set size, and a simple fix, PrefixCP: each class keeps the label registry that existed when it was added. Its old decisions then never change, each class keeps exact class-conditional coverage under exchangeability, and one prefix scan computes all historical normalizers at once. PrefixCP recovers 40.9-58.5% of the set-size gap between never updating the reference and recalibrating, which gives smaller sets but changes old decisions.
