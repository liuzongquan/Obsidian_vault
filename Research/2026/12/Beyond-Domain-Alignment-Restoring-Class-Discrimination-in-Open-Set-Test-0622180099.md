---
title: "Beyond Domain Alignment: Restoring Class Discrimination in Open-Set Test-Time Adaptation"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 74
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.38440"
tags: ["ClassReST", "开集TTA", "类判别恢复"]
---

# Beyond Domain Alignment: Restoring Class Discrimination in Open-Set Test-Time Adaptation

指出域对齐未解决类对应问题，提出用干净-损坏图像对训练空间恢复器，改善已知类识别与未知检测。

[阅读原文](https://arxiv.org/abs/2611.38440)

## 内容

arXiv:2611.38440v1 Announce Type: new
Abstract: When a visual classifier is deployed, environmental changes can corrupt its inputs and cause familiar objects to be misclassified. Open-set continual test-time adaptation (OCTTA) seeks to maintain recognition of known classes while rejecting unknown inputs as visual conditions change. Existing approaches compensate for corruption by aligning feature distributions or preserving relationships among examples. These constraints leave class correspondence unresolved: our counterexample preserves feature statistics and similarities while known-class assignments remain incorrect. Diagnostics of native DOCO show that compensation updates can reduce the adaptation objective and worsen individual correct-class margins.We propose ClassReST (Class-Discriminative Restoration of Spatial Tokens), which learns to correct these residual class confusions using labelled clean-corrupted source image pairs. By comparing the classifier's responses to clean and corrupted views, we train a spatial restorer to recover the class relationships observed in clean images. The learned corrections depend on the input and operate on intermediate visual features, allowing the restorer to address different corruptions without knowing their types. During deployment, the restorer remains frozen and corrects predictions under evolving, history-stabilised domain-compensation states; its outputs do not enter the online adaptation objective. It requires neither target labels nor clean test references. Controlled experiments show that the learned spatial corrections recover residual class errors under matched online states, while the complete system improves known-class recognition and unknown detection across changing corruption conditions.
