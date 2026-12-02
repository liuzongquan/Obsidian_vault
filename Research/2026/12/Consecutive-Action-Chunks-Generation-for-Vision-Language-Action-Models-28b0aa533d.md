---
title: "Consecutive Action Chunks Generation for Vision-Language-Action Models"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 78
published: "2026-12-02T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.01298"
tags: ["VLA", "动作块连续性", "成功率提升"]
---

# Consecutive Action Chunks Generation for Vision-Language-Action Models

提出注意力分散预测器与历史条件参考预测器，改善VLA动作块之间的不连续，真实操作任务成功率由60%升至78%。

[阅读原文](https://arxiv.org/abs/2612.01298)

## 内容

arXiv:2612.01298v1 Announce Type: new
Abstract: Vision-language-action (VLA) models widely adopt action chunking to capture temporal dependencies in action sequences. However, continuity within individual action chunks does not guarantee continuity between successive chunks. Conditioned on the same multimodal context, the action expert can generate different action chunks. At successive replanning steps, resampling may produce action chunks that are incompatible with the ongoing motion, introducing abrupt transitions at chunk boundaries and potentially leading to task failure. To address this issue, we introduce an Attention-based Dispersion Predictor (ADP) and a History-conditioned Reference Predictor (HRP) for selective history guidance. We find that attention patterns in selected heads of the action expert can predict the dispersion of action chunks sampled under the same multimodal context. ADP estimates this dispersion from a single ordinary inference. When predicted dispersion is high, HRP predicts a reference chunk conditioned on the current context and execution history. We select the closest match from multiple VLA-generated action chunks to improve cross-chunk continuity. Our method improves the average success rate of the $\pi\_{0.5}$ baseline from 97.2% to 98.4% across the four LIBERO suites. On two real-world manipulation tasks, it increases the average success rate from 60% to 78%.
