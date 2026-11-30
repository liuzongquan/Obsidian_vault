---
title: "Reflection-Guided Dynamics Rectification for Text-to-Image Generation"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 78
published: "2026-11-30T13:00:00+08:00"
link: "https://arxiv.org/abs/2610.25139"
tags: ["RGDR", "文生图校正", "测试时优化"]
---

# Reflection-Guided Dynamics Rectification for Text-to-Image Generation

提出免训练的动态矫正方法RGDR，把反思转化为采样动力学上的语义引导干预，在四个模型上取得基线1.51-2.68倍矫正增益。

[阅读原文](https://arxiv.org/abs/2610.25139)

## 内容

arXiv:2610.25139v2 Announce Type: replace-cross
Abstract: Fine-grained rectification, which corrects residual errors in outputs from initial optimization, remains a key challenge in test-time optimization (TTO) for image generation, particularly on tasks requiring complex reasoning. In this setting, even when reflection repeatedly points out these errors, models may fail to correct them or even disrupt existing structure, revealing an execution gap between reflection and correction. This gap is particularly difficult to bridge with continued use of classical approaches such as prompt refinement or noise sampling, which treat generation as a black box, leaving the resulting trajectories and outputs uncontrolled. To narrow this gap, we propose Reflection-Guided Dynamics Rectification (RGDR), an effective and controllable paradigm for fine-grained rectification after initial TTO in flow models. This training-free method incorporates semantic guidance into TTO's feedback loop, turning reflection into direct corrective interventions in sampling dynamics. Moreover, RGDR supports continuous adjustment of intervention strength for fine-grained control over generation trajectories. Experiments across text-to-image and image-editing models show that the Target--Reference construction yields the largest rectification gain among the tested variants. Averaged equally across four models, RGDR achieves $1.51$--$2.68\times$ the rectification gain of the compared baselines and the highest gain per VLM token.
