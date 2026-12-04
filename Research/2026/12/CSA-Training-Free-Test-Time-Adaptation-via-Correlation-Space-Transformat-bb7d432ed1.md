---
title: "CSA: Training-Free Test-Time Adaptation via Correlation Space Transformation"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 68
published: "2026-12-04T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.04958"
tags: ["测试时适应", "跨模态对齐", "CLIP"]
---

# CSA: Training-Free Test-Time Adaptation via Correlation Space Transformation

CSA构建目标自适应的跨模态联合空间并门控融合CLIP预测，无需反向传播即提升分布偏移下识别。

[阅读原文](https://arxiv.org/abs/2612.04958)

## 内容

arXiv:2612.04958v1 Announce Type: new
Abstract: This paper aims to address the class-level cross-modal misalignment that limits existing training-free test-time adaptation methods. Existing methods mainly focus on single-modal correction, leaving the class-level correspondence between the two modalities unadapted under distribution shifts. We observe that a residual cross modal gap persists between visual and textual representations after single-modal adaptation, and that reducing it directly improves recognition. Based on this observation, we propose Correlation Space trAnsformation (CSA), a training-free framework that constructs a target-adaptive cross-modal joint space from category-matched visual-textual statistics. A reliability-aware gating mechanism further adaptively integrates the joint-space predictions with the original CLIP predictions. CSA requires neither backpropagation nor parameter updates. Extensive experiments demonstrate that CSA consistently outperforms existing methods across diverse distribution-shift scenarios while improving both cross-modal alignment and test-time generalization.
