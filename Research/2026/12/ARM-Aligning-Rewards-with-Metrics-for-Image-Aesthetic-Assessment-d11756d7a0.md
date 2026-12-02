---
title: "ARM: Aligning Rewards with Metrics for Image Aesthetic Assessment"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 76
published: "2026-12-02T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.01149"
tags: ["ARM", "图像美学评估", "PLCC/SRCC"]
---

# ARM: Aligning Rewards with Metrics for Image Aesthetic Assessment

提出将PLCC与SRCC直接嵌入奖励的强化学习方法ARM，在七个基准上平均两项指标均最优。

[阅读原文](https://arxiv.org/abs/2612.01149)

## 内容

arXiv:2612.01149v1 Announce Type: cross
Abstract: Image aesthetic assessment (IAA) is commonly evaluated with the Pearson linear correlation coefficient (PLCC) and the Spearman rank correlation coefficient (SRCC), which measure the agreement between predicted and reference scores. However, the absolute-error and pairwise-preference rewards used by existing reinforcement learning methods do not explicitly optimize either metric. We propose ARM (Aligning Rewards with Metrics), a reinforcement learning method that incorporates PLCC and SRCC directly into the reward. ARM samples multiple responses per image, assembles score lists from images of the same dataset, and uses a combination of PLCC and SRCC as the list-level objective. To obtain response-level feedback, ARM builds a counterfactual list by replacing one predicted score with the mean score of the other responses for the same image while keeping the predictions for all other images fixed. The difference between the objectives of the original and the counterfactual list is a reward that measures the contribution of this response to the list-level correlation. We evaluate ARM on six public benchmarks and on ARM-5K, a new test set built from 20K internal OPPO smartphone photographs. Averaged over the seven benchmarks, ARM achieves the highest PLCC and SRCC among all compared methods, with relative improvements of 3.18\% and 3.62\% over Aes-R1, the strongest reinforcement learning baseline.
