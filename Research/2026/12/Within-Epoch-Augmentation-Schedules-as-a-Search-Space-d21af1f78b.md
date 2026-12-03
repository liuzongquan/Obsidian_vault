---
title: "Within-Epoch Augmentation Schedules as a Search Space"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 73
published: "2026-12-03T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.03939"
tags: ["数据增强", "调度搜索", "TPE"]
---

# Within-Epoch Augmentation Schedules as a Search Space

把epoch内增强的组合与顺序作为搜索空间，在Imagenette上评测571种调度，最优组合超最强单一策略1.8点。

[阅读原文](https://arxiv.org/abs/2612.03939)

## 内容

arXiv:2612.03939v1 Announce Type: new
Abstract: Data augmentation, which manufactures extra training examples by transforming existing ones, appears in nearly every image-classification pipeline. These methods are almost always applied as a stationary policy, one method at one strength held constant throughout training. Where the time axis has been touched for this family it has been through rules that vary one method at a time, mostly fixed by hand in advance. To our knowledge the within-epoch composition and order of these methods has not been treated as a space to search, and no corpus of evaluated schedules exists on which search algorithms can be compared. We ask whether the arrangement of that augmentation, which methods apply at which strengths in which order, changes accuracy enough to repay searching for a good one. We define a schedule as an ordered list of segments and evaluate 571 of them on Imagenette with ResNet-18. Augmentation itself matters in both directions: 94.6% of the schedules beat an unaugmented reference, while the worst falls 14 points below it. Arrangement appears to pay on top of that. The best composed schedule exceeds the strongest single-method policy we tested, the cheap alternative, by 1.8 points, a margin that also carries the strength tuning and the deeper search behind it. Reordering a schedule's segments, holding its methods, strengths and fractions fixed, changes accuracy by 1.9 points on average in single-seed runs, which this design cannot yet separate from seed noise. In a single run of each, TPE search reaches 0.8456 against the 0.8310 random search returns on the same budget of 100 evaluations, and stays first when the winners are re-evaluated at three seeds. An LLM fine-tuned on accuracy-ordered pairs shows no reliable benefit over the same model prompted few-shot at 1.9 times the candidate budget.
