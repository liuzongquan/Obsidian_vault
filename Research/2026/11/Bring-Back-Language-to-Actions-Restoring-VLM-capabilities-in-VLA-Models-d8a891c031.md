---
title: "Bring Back Language to Actions: Restoring VLM capabilities in VLA Models via Parameter Merging"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 75
published: "2026-11-17T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.18891"
tags: ["VLA参数合并", "灾难性遗忘", "SVD"]
---

# Bring Back Language to Actions: Restoring VLM capabilities in VLA Models via Parameter Merging

对VLM与VLA权重差做SVD并学习各分量混合系数，无需重训练即同时保住动作预测与原视觉语言能力。

[阅读原文](https://arxiv.org/abs/2611.18891)

## 内容

arXiv:2611.18891v1 Announce Type: cross
Abstract: Vision-Language-Action models (VLAs) are obtained by fine-tuning pre-trained Vision-Language Models (VLMs) on robot demonstration data, enabling action prediction from visual observations and language instructions. However, this fine-tuning induces catastrophic forgetting, substantially degrading the semantic and visual grounding capabilities of the original VLM. We address this by merging the parameters of a VLM and its VLA derivative without retraining either model. Concretely, we extract the task vector (the difference between VLA and VLM weights) and decompose it via Singular Value Decomposition. For each component, we learn a scalar mixing coefficient controlling how much of the VLA adaptation is retained, optimised to jointly preserve action prediction and vision-language capabilities. Experiments show that our merged model performs well on both axes simultaneously, consistently outperforming established merging baselines.
