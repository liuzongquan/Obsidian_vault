---
title: "CLAP: Direct VLM-to-VLA Adaptation via Language-Action Grounding"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 84
published: "2026-11-04T13:00:00+08:00"
link: "https://arxiv.org/abs/2607.08974"
tags: ["CLAP", "VLA", "LIBERO 90.8%"]
---

# CLAP: Direct VLM-to-VLA Adaptation via Language-Action Grounding

以语言动作描述因果约束动作token预测，2B模型LIBERO达90.8%，真机UR5e成功率60%，开源0.8B-4B权重。

[阅读原文](https://arxiv.org/abs/2607.08974)

## 内容

arXiv:2607.08974v2 Announce Type: replace-cross
Abstract: Vision-language-action models (VLAs) inherit semantic capabilities from pretrained VLMs, yet large-scale post-training on robot data and architectural modifications can reshape the backbone so extensively that it becomes difficult to isolate what the VLM contributes to control. Directly converting pretrained VLMs into VLAs with minimal architectural change offers a more transparent path to understanding how VLM capabilities transfer across model scales. The core obstacle is output-distribution mismatch: predicting actions as bare numeric token sequences moves generation away from the VLM's pretrained language distribution, degrading the capabilities we seek to preserve. To address this, we propose CLAP (Causal Language-Action Prediction), which prepends each numeric action sequence with a natural-language action description, causally conditioning precise action-token prediction on a language-action plan without modifying the backbone architecture. With only 4-5 hours of training, 2B CLAP achieves 90.8% on LIBERO (+14.9 pt over VLA-0) and improves robustness on LIBERO-PRO under language, object, and spatial perturbations. Ablations attribute the gains to action-grounded language semantics, and on a real UR5e robot 2B CLAP reaches 60% success against 15% for matched VLA-0. We release CLAP at 0.8B, 2B, and 4B as an open-weight, multi-scale compact VLA family from a single VLM lineage, enabling controlled analysis of VLM-to-VLA capability transfer.
