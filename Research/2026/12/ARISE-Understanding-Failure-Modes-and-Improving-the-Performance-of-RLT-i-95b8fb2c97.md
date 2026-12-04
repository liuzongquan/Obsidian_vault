---
title: "ARISE: Understanding Failure Modes and Improving the Performance of RLT in Practice"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 78
published: "2026-12-04T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.05720"
tags: ["ARISE", "VLA", "在线RL"]
---

# ARISE: Understanding Failure Modes and Improving the Performance of RLT in Practice

分析RLT在线强化学习失败模式并提出ARISE训练配方，字母集合任务560回合成功率达78%。

[阅读原文](https://arxiv.org/abs/2612.05720)

## 内容

arXiv:2612.05720v1 Announce Type: new
Abstract: Online reinforcement learning (RL) can improve the diverse manipulation capabilities of pretrained vision-language-action (VLA) models, especially in millimeter-level precision alignment, but directly fine-tuning the full model online is expensive and can erode pretrained competence. RL Token (RLT) sidesteps this cost: it keeps the VLA frozen and learns a small actor-critic over a compact token readout of its features, raising success rates and execution speed after only a few hours of online practice. However, these improvements do not always materialize in practice: in our experiments, the public RLInf implementation of RLT can fail to learn at all, exhibiting failure modes such as Critic hacking and failed capability inheritance. We analyze how each failure arises in controlled experiments and propose Anchored Residual Improvement from Successful Experience (ARISE), a training recipe that prevents these failures and improves beyond RLInf-RLT. ARISE comprises five techniques---Split-Path Clipping, Critic LayerNorm, a Residual Actor, Success Anchors, and Chunk-Level gSDE. Across three precision-manipulation benchmarks, ARISE consistently outperforms RLInf-RLT---on Letter Ensemble it reaches 78% test success with 560 online episodes, fewer than half the 1,200 RLInf-RLT needs even with Critic LayerNorm (collapsing to 0% without it), and on RoboDojo Build Tower it reaches 74% success while RLInf-RLT's Actor remains at 0% despite a 60% frozen-VLA baseline.
