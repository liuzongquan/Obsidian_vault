---
title: "Revision, Not Restart: Revisable Visual Plans for Closed-Loop World-Action Models"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 78
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2609.35439"
tags: ["RTP", "世界动作模型", "视觉计划修订"]
---

# Revision, Not Restart: Revisable Visual Plans for Closed-Loop World-Action Models

提出可修订时序规划，用修订桥接复用视觉预测，RoboMME成功率48.6%。

[阅读原文](https://arxiv.org/abs/2609.35439)

## 内容

arXiv:2609.35439v2 Announce Type: replace-cross
Abstract: World-action models use predicted visual futures to condition robot actions, yet execution feedback can invalidate parts of a prediction while leaving its task structure useful. We propose Revisable Temporal Planning (RTP), which maintains the visual future as a persistent action condition and revises it after feedback. Its central mechanism is a learned revision bridge: it resumes an intermediate state saved during visual generation and adapts its continuation to current observations. Visual and action supervision connect this revision to subsequent control. Time-aware history supplies observed evidence, and an adaptive policy selects retention, bridge revision, or fresh replanning from new noise before decoding the next action. On RoboMME and RMBench, RTP achieves task-averaged success rates of 48.6% and 84.8%, respectively. Matched comparisons support learned continuation; estimated checkpoint-source and action-prefix effects are positive but less precisely resolved. These results connect feedback-driven visual-plan revision to closed-loop task performance. Project Page: https://buaa-colalab.github.io/RTP/
