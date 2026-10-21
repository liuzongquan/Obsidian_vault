---
title: "HumanSkill-4D: Training-Free Language Querying of Animatable Gaussian Avatars in Space and Time"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 74
published: "2026-10-21T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.24452"
tags: ["HumanSkill-4D", "高斯化身", "语言查询分割"]
---

# HumanSkill-4D: Training-Free Language Querying of Animatable Gaussian Avatars in Space and Time

论文提出免训练框架 HumanSkill-4D，用共享的多模态大模型与几何算子按语言查询分割可动高斯化身区域与动作时段。

[阅读原文](https://arxiv.org/abs/2610.24452)

## 内容

arXiv:2610.24452v2 Announce Type: replace-cross
Abstract: We introduce avatar referring segmentation, which selects regions of animatable Gaussian avatars from language queries. A query can also specify a pose or motion to select matching intervals. This lets users interact with avatars for local editing and motion inspection. However, making these selections with existing language Gaussian splatting methods poses two challenges: adjacent parts and garments are hard to separate and may be referred to indirectly (region ambiguity), while fine-grained motions can look alike in RGB (motion ambiguity). We address these challenges with HumanSkill-4D, a training-free framework that shares a multimodal large language model (MLLM) and geometric operators across avatars. For each avatar, a semantic memory links body-part and garment categories to persistent Gaussian regions and appearance descriptions. The MLLM uses category names and descriptions to select categories by appearance, relation, or function. To find matching intervals, it composes operators into programs that check query conditions on driving joint trajectories stored in a motion memory. These category choices and operator outputs make selections traceable, while composing or adding operators supports new motion conditions. To evaluate this task, we introduce three human-annotated benchmarks and show that HumanSkill-4D outperforms the baselines in part segmentation and 3D and 4D referring segmentation, with compact memories and only minutes of setup per avatar.
