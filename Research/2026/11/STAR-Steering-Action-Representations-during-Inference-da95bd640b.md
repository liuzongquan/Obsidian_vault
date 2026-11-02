---
title: "STAR: Steering Action Representations during Inference"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 76
published: "2026-11-02T13:00:00+08:00"
link: "https://arxiv.org/abs/2610.41009"
tags: ["VLA", "动作表示", "免训练推理"]
---

# STAR: Steering Action Representations during Inference

提出STAR免训练推理方法，用晚期残差更新的指数滑动平均弥补动作表示视觉接地缺口，任务成功率提升4.0pp。

[阅读原文](https://arxiv.org/abs/2610.41009)

## 内容

arXiv:2610.41009v1 Announce Type: cross
Abstract: Vision-language-action models (VLAs) map language instructions and visual observations to robot actions, showing strong capabilities across robotic manipulation tasks. However, in our probing experiment, we find that action representations near the action output do not fully preserve task-relevant visual grounding. Motivated by this late-layer grounding gap, we introduce STAR, for STeering Action Representations, a training-free inference method for pre-trained VLAs. STAR applies an exponential moving average over late-layer residual updates, allowing later action representations to inherit object-aware update directions from earlier layers without model updates or architectural changes. It further uses recent proprioceptive states to adapt the mixing strength, using conservative mixing when execution dynamics change rapidly. Experiments on robot manipulation benchmarks show that STAR improves late-layer object awareness and increases average task success rates by 4.0 percentage points. Our code is available at https://github.com/PKU-VaLuE-Lab/STAR.
