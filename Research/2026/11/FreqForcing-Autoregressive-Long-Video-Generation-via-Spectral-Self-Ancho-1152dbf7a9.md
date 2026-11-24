---
title: "FreqForcing: Autoregressive Long Video Generation via Spectral Self-Anchoring"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 81
published: "2026-11-24T13:00:00+08:00"
link: "https://arxiv.org/abs/2607.27110"
tags: ["FreqForcing", "长视频生成", "频谱自锚定"]
---

# FreqForcing: Autoregressive Long Video Generation via Spectral Self-Anchoring

提出免训练频谱自锚定方法修正长视频自回归生成的注意力输出，将5秒模型扩展至分钟级生成。

[阅读原文](https://arxiv.org/abs/2607.27110)

## 内容

arXiv:2607.27110v3 Announce Type: replace
Abstract: Autoregressive video diffusion models enable real-time streaming video generation. However, errors introduced during self-rollout accumulate over long horizons, manifesting as color drift, motion stagnation, and eventual visual collapse. Existing training-free methods attribute error accumulation to the loss of historical context and use attention sink to compensate for this loss. However, we find that visual degradation primarily stems from erroneous historical tokens, whose key-value pairs distort attention outputs. Although attention sink partially alleviates this issue, visual degradation persists. Motivated by the above analysis, we propose FreqForcing, a training-free framework that rectifies attention outputs in long-video generation via Spectral Self-Anchoring (SSA). The proposed SSA leverages the low-frequency components of anchor attention to maintain long-horizon visual stability, while preserving recent changes through the high-frequency components of local attention. FreqForcing extends models pretrained on 5s clips to minutes-long generation without finetuning. Extensive experiments show that FreqForcing outperforms existing training-free methods quantitatively and qualitatively.
