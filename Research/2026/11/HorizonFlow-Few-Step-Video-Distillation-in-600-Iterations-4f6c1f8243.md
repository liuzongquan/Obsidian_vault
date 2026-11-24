---
title: "HorizonFlow: Few-Step Video Distillation in 600 Iterations"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 85
published: "2026-11-24T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.29431"
tags: ["HorizonFlow", "视频蒸馏", "600次迭代"]
---

# HorizonFlow: Few-Step Video Distillation in 600 Iterations

HorizonFlow解耦运动与布局校正，600次迭代将Wan2.1蒸馏为4步视频模型并在VBench领先。

[阅读原文](https://arxiv.org/abs/2611.29431)

## 内容

arXiv:2611.29431v1 Announce Type: new
Abstract: Distribution matching distillation (DMD) enables fast video generation by distilling a multi-step teacher into a few-step student. However, DMD-based methods often suffer from unnatural motion and costly training. We trace these limitations to the DMD gradient, which jointly optimizes appearance, layout, and motion without distinguishing their learning dynamics. Its static component, which carries appearance and layout, has a much higher signal-to-noise ratio than its motion component. As a result, per-frame quality converges within a few hundred iterations, whereas motion lags far behind. Beyond being noisy, the gradient also lacks two signals. (1) Video VAEs encode several frames into one latent frame (four in Wan2.1), and the gradient provides little guidance for spreading motion over these frames, causing periodic stutter. (2) DMD does not constrain the final sampling step to preserve the layout set by earlier steps, so objects merge and drift once the video moves. We propose HorizonFlow, which decouples the correction of motion from that of layout. It keeps the DMD loss and only shifts its regression target, with one training-only correction in the motion component and one in the orthogonal layout component. Chunk Evenness addresses (1) by spreading the motion of each latent chunk evenly over its frames, and Semantic Commitment addresses (2) by anchoring the coarse layout to the teacher's completion of the student's last step. In only 600 iterations, HorizonFlow distills Wan2.1-T2V-1.3B into a 4-step model using 8.4k training samples, 4.6-304$\times$ fewer than prior work. On VBench, HorizonFlow outperforms all released few-step Wan2.1-T2V-1.3B models. The same recipe transfers to Cosmos-Predict2.5-2B, where our student outperforms NVIDIA's distilled model. Code: https://github.com/XIANGLONGGUO/HorizonFlow-repo
