---
title: "STAR: Steering Action Representations with Proprioception for VLA Inference"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 80
published: "2026-11-09T13:00:00+08:00"
link: "https://arxiv.org/abs/2610.41009"
tags: ["STAR", "VLA", "本体感知"]
---

# STAR: Steering Action Representations with Proprioception for VLA Inference

提出免训练推理方法STAR，用晚期残差指数滑动平均与本体感知调节，提升VLA操作任务成功率4个百分点。

[阅读原文](https://arxiv.org/abs/2610.41009)

## 内容

arXiv:2610.41009v2 Announce Type: replace-cross
Abstract: Vision-language-action models (VLAs) map language instructions and visual observations to robot actions, showing strong capabilities across robotic manipulation tasks. However, in our probing experiment, we find that action representations near the action output do not fully preserve task-relevant visual grounding. Motivated by this late-layer grounding gap, we introduce STAR, for STeering Action Representations, a training-free inference method for pre-trained VLAs. STAR applies an exponential moving average over late-layer residual updates, allowing later action representations to inherit object-aware update directions from earlier layers without model updates or architectural changes. It further uses recent proprioceptive states to adapt the mixing strength, using conservative mixing when execution dynamics change rapidly. Experiments on robot manipulation benchmarks show that STAR improves late-layer object awareness and increases average task success rates by 4.0 percentage points. Our code is available at https://github.com/PKU-VaLuE-Lab/STAR.
