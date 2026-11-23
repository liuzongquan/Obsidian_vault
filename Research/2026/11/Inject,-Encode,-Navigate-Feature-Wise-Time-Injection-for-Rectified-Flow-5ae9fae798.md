---
title: "Inject, Encode, Navigate: Feature-Wise Time Injection for Rectified Flow with Bidirectional Feature Encoding"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 79
published: "2026-11-23T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.27179"
tags: ["rectified flow", "视觉导航", "时间步条件"]
---

# Inject, Encode, Navigate: Feature-Wise Time Injection for Rectified Flow with Bidirectional Feature Encoding

提出特征级时间步条件与双向Mamba视觉编码的rectified flow导航策略，单步推理在多个数据集上优于基线方法。

[阅读原文](https://arxiv.org/abs/2611.27179)

## 内容

arXiv:2611.27179v1 Announce Type: cross
Abstract: Vision-model-based robotic navigation has gained increasing popularity, yet existing approaches still struggle to deliver effective and efficient navigation performance, \textit{e.g.}, diffusion-based policies that require costly iterative denoising. In this work, we propose three improvements to bridge these gaps. First, we adopt a rectified flow framework to reduce the required inference steps to one while achieving comparable or even superior performance. Second, we leverage a bidirectional Mamba-based visual encoder that employs selective state-space modeling to more effectively capture bidirectional temporal dependencies across observation frames, even with longer input sequences. Most importantly, we find that na\"{i}vely combining these two components to balance accuracy with inference speed yields no further performance gains or even produces inferior results. Upon extensive analysis, we realized that the root cause lies in the fact that the Hydra-derived temporal context is shared unchanged across all flow timesteps, and timestep information is introduced only within the velocity network. This weak coupling limits the model's ability to adaptively exploit temporal visual features at different flow states. To address this, we propose a feature-wise timestep conditioning design that explicitly conditions the visual embedding on the flow timestep, enabling noise-level-aware trajectory generation, thereby restoring a meaningful gradient pathway and enabling coherent interaction between the rectified flow and the temporal encoder. Extensive quantitative and qualitative experiments across multiple datasets demonstrate that our approach consistently outperforms both baseline and competitive methods.
