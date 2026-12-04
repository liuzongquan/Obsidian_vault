---
title: "ReferClearly - Enabling Referring Segmentation on Specialized Domains with Expressions from Reinforcement Learning Enhanced VLMs"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 79
published: "2026-12-04T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.05643"
tags: ["ReferClearly", "指代分割", "强化学习"]
---

# ReferClearly - Enabling Referring Segmentation on Specialized Domains with Expressions from Reinforcement Learning Enhanced VLMs

用分割精度作为奖励强化学习VLM生成更精确指代表达，特殊域分割平均提升20点。

[阅读原文](https://arxiv.org/abs/2612.05643)

## 内容

arXiv:2612.05643v1 Announce Type: new
Abstract: Although referring image segmentation made recently remarkable progress on natural images, it is still far from being solved for specialized domains where reliable referring expressions are missing. A popular approach for overcoming this lack of textual data consists in leveraging Vision Language Models (VLMs) to generate synthetic training expressions. However, VLMs are known for generating imprecise referring expressions and finetuning referring segmentation models with these off-the-shelf expressions leads to insufficient segmentation accuracies. To address this issue without requiring expensive human written expressions, we propose ReferClearly. Our method adapts the VLM with reinforcement learning to obtain more precise referring expressions. As a reward signal, ReferClearly uses the segmentation accuracy of the to-be-trained segmentation model. We then utilize these enhanced training expressions to finetune the downstream referring segmentation model on new domains. In extensive experiments, we demonstrate the effectiveness of our method on various specialized image domains. We find that aligning the VLM leads to enhanced synthetic expressions and, hence, accuracy improvements in the referring segmentation model. In comparison to segmentation models pretrained on natural images only, ReferClearly improves segmentation accuracy by 20 percentage points on average. Compared against finetuning with off-the-shelf expressions, we observe an average increase of 11 percentage points.
