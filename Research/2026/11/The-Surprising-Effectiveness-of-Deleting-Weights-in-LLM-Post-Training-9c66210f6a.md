---
title: "The Surprising Effectiveness of Deleting Weights in LLM Post-Training"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 81
published: "2026-11-10T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.10866"
tags: ["权重置零", "0.05%权重", "抗遗忘"]
---

# The Surprising Effectiveness of Deleting Weights in LLM Post-Training

论文发现只将不足0.05%权重置零，即可在RLVR、SFT与在线蒸馏上匹配全量微调，且持续学习遗忘显著更少。

[阅读原文](https://arxiv.org/abs/2611.10866)

## 内容

arXiv:2611.10866v1 Announce Type: cross
Abstract: How little of a pretrained large language model (LLM) has to change for it to acquire new capabilities? We find that zeroing fewer than 0.05% of its weights, with no other modification, matches full fine-tuning (FFT) at scale across three LLM post-training regimes: reinforcement learning with verifiable rewards, supervised fine-tuning, and on-policy distillation. Our method, Deletion Tuning, learns a binary mask over the gate projection of transformer blocks. Two practical advantages follow: the trained mask is hundreds to thousands of times smaller than the corresponding FFT checkpoint, and Deletion Tuning forgets far less, which addresses a central challenge in continual learning. Under reinforcement learning, its prior-task accuracy stays near the base level while FFT, LoRA, and random sparse fine-tuning lose up to 5.4 points. To understand why masking alone suffices, we analyze the geometry of the learned weight changes under reinforcement learning using stable rank, spectrum drift, and principal-weight overlap. Compared with LoRA and random sparse fine-tuning, Deletion Tuning is closest to FFT across the three measures.
