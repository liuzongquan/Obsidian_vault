---
title: "Denoising Mutual Knowledge Distillation in Bi-Directional Multiple Instance Learning"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 78
published: "2026-11-02T13:00:00+08:00"
link: "https://arxiv.org/abs/2505.12074"
tags: ["多实例学习", "知识蒸馏", "病理"]
---

# Denoising Mutual Knowledge Distillation in Bi-Directional Multiple Instance Learning

提出双向多实例学习中的去噪互知识蒸馏，用弱到强泛化校正伪标签，提升包级和实例级预测。

[阅读原文](https://arxiv.org/abs/2505.12074)

## 内容

arXiv:2505.12074v3 Announce Type: replace
Abstract: Multiple Instance Learning is the predominant method for Whole Slide Image classification in digital pathology, enabling the use of slide-level labels to supervise model training. Although MIL eliminates the tedious fine-grained annotation process for supervised learning, whether it can learn accurate bag- and instance-level classifiers remains a question. To address the issue, instance-level classifiers and instance masks were incorporated to ground the prediction on supporting patches. These methods, while practically improving the performance of MIL methods, may potentially introduce noisy labels. We propose to bridge the gap between commonly used MIL and fully supervised learning by augmenting both the bag- and instance-level learning processes with pseudo-label correction capabilities elicited from weak to strong generalization techniques. The proposed algorithm improves the performance of dual-level MIL algorithms on both bag- and instance-level predictions. Experiments on public pathology datasets showcase the advantage of the proposed methods.
