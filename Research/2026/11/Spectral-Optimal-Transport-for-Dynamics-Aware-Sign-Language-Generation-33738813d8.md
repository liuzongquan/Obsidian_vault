---
title: "Spectral Optimal Transport for Dynamics-Aware Sign Language Generation"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 78
published: "2026-11-27T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.33818"
tags: ["Spectral OT", "手语生成", "流模型"]
---

# Spectral Optimal Transport for Dynamics-Aware Sign Language Generation

论文提出谱最优传输SOT，在姿态空间成本中加入频谱特征距离，改善无分类器引导下的手语生成质量。

[阅读原文](https://arxiv.org/abs/2611.33818)

## 内容

arXiv:2611.33818v1 Announce Type: new
Abstract: Sign language generation (SLG) translates spoken-language text into pose sequences that convey its meaning. Recently, flow-based models with optimal transport (OT) have become a strong SLG baseline by handling the one-to-many nature of text-to-sign. While classifier-free guidance (CFG) could be applied to further strengthen the semantic alignment theoretically, its training involves conditional and unconditional training, which may contradict the pose-space OT, thus reducing the generation quality. Under the condition dropout, one noise sample can be paired with target motions exhibiting incompatible motion dynamics, interfering with the semantic guidance when the text condition is present. To address this issue, we propose Spectral Optimal Transport (SOT), which augments the pose-space cost with a spectral feature distance, reweighting the coupling toward the temporal-frequency structure of the target motions, thereby improving the performance when using CFG. The quantitative and qualitative experiments demonstrate the effectiveness of the proposed method.
