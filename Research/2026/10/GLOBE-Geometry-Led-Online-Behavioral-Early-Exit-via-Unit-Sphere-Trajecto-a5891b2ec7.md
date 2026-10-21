---
title: "GLOBE: Geometry-Led Online Behavioral Early Exit via Unit-Sphere Trajectories"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 80
published: "2026-10-21T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.25970"
tags: ["GLOBE", "思维链早停", "单位球轨迹"]
---

# GLOBE: Geometry-Led Online Behavioral Early Exit via Unit-Sphere Trajectories

提出免训练在线早停算法GLOBE，减少49.7%输出token且保持推理准确率。

[阅读原文](https://arxiv.org/abs/2610.25970)

## 内容

arXiv:2610.25970v1 Announce Type: cross
Abstract: Chain-of-thought (CoT) reasoning can improve problem solving, but models often keep generating after the correct answer is already reachable; the extra steps raise serving costs and may replace a correct intermediate result with an incorrect one. We propose GLOBE (Geometry-Led Online Behavioral Early Exit), an online, training-free algorithm that terminates the model's CoT process early. GLOBE embeds each completed reasoning segment as a point on a unit sphere and reads the shape of the resulting semantic trajectory. GLOBE first applies a trial phase that generates short trial answers in a separate branch, stopping the main stream on an accepted trial after checking confidence against a threshold. If generation continues, a trajectory phase stops the stream once this path repeatedly reverses direction with little net progress. On five benchmarks including mathematical reasoning, tool calling, and agent memory, GLOBE cuts output tokens by 49.7% and active end-to-end wall time (E2E) by 51.0% across two models, and achieves a five-task average of 80.58%, comparable to Full CoT.
