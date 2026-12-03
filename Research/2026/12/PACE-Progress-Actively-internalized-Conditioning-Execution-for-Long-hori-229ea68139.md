---
title: "PACE: Progress Actively-internalized Conditioning Execution for Long-horizon Manipulation"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 83
published: "2026-12-03T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.04051"
tags: ["PACE", "VLA", "长时程操作"]
---

# PACE: Progress Actively-internalized Conditioning Execution for Long-horizon Manipulation

提出PACE将任务进度内化为预测接口，用前瞻锚点与进度状态条件化动作解码，LIBERO达98.7%，真实世界74%。

[阅读原文](https://arxiv.org/abs/2612.04051)

## 内容

arXiv:2612.04051v1 Announce Type: cross
Abstract: Vision-language-action (VLA) models have made rapid progress in robotic manipulation, yet the policy acts with no sense of the pace at which its own execution unfolds, whether it is advancing, stalling, or has quietly gone wrong, especially for long-horizon tasks. Recent methods supply progress through external reward models or as an auxiliary prediction inside the policy, but the signal runs alongside action generation rather than actively shaping it. Moreover, progress is inherently tied to the terminal state, making estimation fragile when the policy lacks an internal awareness of where the task should end. To this end, we propose PACE, which actively internalizes task progress as a predictive interface bridging commitment and execution, equipping the policy with a calibrated sense of the pace at which it advances toward task completion. Specifically, we first equip the VLA with a foresight anchor, a predicted terminal representation from observation and instruction, from which progress emerges as a geometric projection. Building on this anchor, the model perceives a compact past-present-future progress state capturing how much the last step advanced, how far execution has come, and how far the next step should go. This predicted progress further actively conditions the action decoder to guide the prediction, while the gap between committed and realized increments provides a built-in consistency check for lightweight failure detection. Experiments across LIBERO, SimplerEnv, and real-world single-arm and bimanual platforms show that PACE achieves 98.7% on LIBERO and 74% on real-world manipulation, with consistent gains especially on long-horizon tasks. Robustness and stable generalization across diverse scenarios confirm the advantage of internalizing progress within the policy, validating a calibrated sense of execution pace as an effective paradigm for long-horizon robot control.
