---
title: "Temporal Weight Surgery: Repairing Video Grounding with LLM Editors"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 78
published: "2026-11-26T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.33339"
tags: ["TWS", "视频定位", "权重编辑"]
---

# Temporal Weight Surgery: Repairing Video Grounding with LLM Editors

提出Temporal Weight Surgery，用通用LLM无梯度地定位并修复视频定位模型的时间错误，最大编辑在1215个新问题上提升7.9 mIoU。

[阅读原文](https://arxiv.org/abs/2611.33339)

## 内容

arXiv:2611.33339v1 Announce Type: cross
Abstract: A surgeon first finds what is wrong, then fixes only that part. We use this idea for video grounding, where video-language models often find the right moment in a long video but write its time wrong. In Temporal Weight Surgery (TWS), a general-purpose LLM reads the model's weights and activations, finds where the error arises and repairs it there, without gradients. Separate sessions find the same cause, and this diagnosis of where and why the model fails is our main contribution. Three GPT-6 Astra sessions trace a dropped digit in TimeLens-8B to one MLP layer, and the largest edit gains 7.9 mIoU on 1,215 unseen questions and 18.3 on videos of 30 minutes or more. Two Claude Opus 5.5 sessions trace minutes written as seconds in Qwen3-VL-8B to the separator and gain 2.9 and 1.3. Before any edit, its answers often have the right minute and the wrong separator, and fixing only the separator lifts their mIoU from 13.1 to 19.2. Every improving edit beats a random edit of its size, and the edited models run as fast as before.
