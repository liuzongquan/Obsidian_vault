---
title: "LiRA-Bench: Fine-Grained Evaluation of Lighting Robustness and Augmentation for Robotic Manipulation"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 72
published: "2026-12-02T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.02179"
tags: ["LiRA-Bench", "光照鲁棒性", "机器人操作"]
---

# LiRA-Bench: Fine-Grained Evaluation of Lighting Robustness and Augmentation for Robotic Manipulation

构建细粒度光照鲁棒性基准，覆盖7任务31个外观维度与9种复合光照，发现聚合评分会掩盖单因素严重失效。

[阅读原文](https://arxiv.org/abs/2612.02179)

## 内容

arXiv:2612.02179v1 Announce Type: cross
Abstract: Existing robotic manipulation benchmarks typically treat illumination as a coarse distribution shift, obscuring factor-specific failures and the targeted benefits of training-time lighting augmentation. We introduce LiRA-Bench, a fine-grained benchmark for illumination robustness in robotic manipulation. It covers 7 tasks, 31 single-factor appearance dimensions, 9 compound lighting conditions, and 3 severity levels. Its two-stage protocol evaluates policy robustness to lighting variations and the success-rate gains from lighting augmentation under matched training budgets. Experiments reveal strong factor and task dependence: changes in spatial lighting structure, such as shadows, highlights, and light direction, generally cause greater degradation than global brightness changes, while sensitivity to color depends on task semantics. Augmentation gains are likewise factor- and task-specific. Comparisons with coarse lighting scores further show that aggregation can mask severe factor-level failures and localized success-rate gains under perturbed lighting. LiRA-Bench provides a reproducible standard for diagnosing illumination-induced failures and evaluating lighting augmentation methods.
