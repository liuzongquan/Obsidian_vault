---
title: "AuditMap: Self-Auditing Spatial Video Agents with Persistent Map"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 83
published: "2026-12-02T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.00260"
tags: ["AuditMap", "空间推理", "工具审计"]
---

# AuditMap: Self-Auditing Spatial Video Agents with Persistent Map

提出AuditMap，用持久地图审计空间视频Agent的3D测量参数。

[阅读原文](https://arxiv.org/abs/2612.00260)

## 内容

arXiv:2612.00260v1 Announce Type: cross
Abstract: Vision-Language Model agents can query geometric tools, yet a plausible tool response may describe the wrong object when the agent supplies an incorrect input. Reusing such a measurement can propagate the error through subsequent reasoning and memory. To address this problem, we introduce AuditMap, an auditing method that checks 3D measurement tool arguments against grounding visual input, requests re-observation after failed checks, and retains the resulting evidence in a persistent map. When later evidence resolves an earlier failure, AuditMap can replace that tool response and regenerate the continuation while retaining acquired observations. We evaluate AuditMap with five backbones on two spatial benchmarks. Qwen3.8-27B reaches 68.1% on VSI-Bench-Debiased, 14.4 percentage points above direct answering. Successful teacher rollouts also provide supervised tool-use trajectories: after one training epoch, Qwen3.5-9B with AuditMap reaches 62.7%, compared with 48.1% for pretrained direct answering on the same questions. Code is available at https://github.com/weixingW/AuditMap.
