---
title: "Visual Authority Drift: How GUI Choice Architecture Induces Authorization Failures in Agents"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 79
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.38080"
tags: ["GUI智能体", "授权漂移", "VAD-Bench"]
---

# Visual Authority Drift: How GUI Choice Architecture Induces Authorization Failures in Agents

提出VAD-Bench量化GUI选择架构导致的授权漂移，互授权验证把最低权限正确率提至96%-100%且保持任务成功。

[阅读原文](https://arxiv.org/abs/2611.38080)

## 内容

arXiv:2611.38080v1 Announce Type: cross
Abstract: GUI-agent research has highlighted the importance of authorization and demonstrated induced overreach. Yet authority studies focus mainly on attacks, while GUI choice architecture (GCA) research examines deception susceptibility and task execution. Whether GCA undermines task-specific authorization remains unclear. We investigate visual authority drift (VAD), where GCA-induced authorization decisions deviate from the minimum permissions required by a user's task. We introduce VAD-Bench, a controlled benchmark covering multiple authorization scenarios, GCA mechanisms, and steering directions. Across three GUI agents on single-permission tasks, combined overreach-oriented cues preserve 98-100% task success while least-privilege correctness falls to 12-40%. Conversely, preselecting the minimum required permission achieves 96% correct authorization but only 64% task success. Our proposed Mutual Authorization Verification (MAV) improves authorization correctness to 96-100% while maintaining 98-100% task success under the same overreach-oriented conditions. Our findings show that GUI-agent authorization risks extend beyond attacks to GCA itself, motivating evaluation and verification that jointly consider task success and permission correctness. Our code and VAD-Bench are available at https://github.com/carrotluoy/vad/tree/main.
