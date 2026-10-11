---
title: "ActiveMedAgent: Cost-Aware Trajectory Learning for Multimodal Medical Diagnosis"
source: "arXiv Papers(cs.AI)"
category: "学术研究"
score: 78
published: "2026-10-10T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.11140"
tags: ["ActiveMedAgent", "成本感知", "医疗诊断"]
---

# ActiveMedAgent: Cost-Aware Trajectory Learning for Multimodal Medical Diagnosis

提出成本感知的序贯多模态医疗诊断Agent，按诊断效用减成本选择检查，并发现信息过载效应。

[阅读原文](https://arxiv.org/abs/2610.11140)

## 内容

arXiv:2610.11140v1 Announce Type: cross
Abstract: Clinical diagnosis is inherently sequential: clinicians escalate from cheap to costly tests only when additional evidence is expected to resolve diagnostic uncertainty. We present ActiveMedAgent, a framework that brings this cost-aware sequential logic to multimodal medical AI. Given a frozen, API-accessed vision-language model, ActiveMedAgent tracks probability distributions over candidate diagnoses and scores each acquisition by its per-step diagnostic utility minus cost. A lightweight MLP controller is then trained offline on these scored trajectories, learning when to request additional evidence and when to commit. Across three commonly used benchmarks, trajectory-based policy learning consistently outperforms both unguided acquisition and full-modality baselines. Notably, we identify an information overload effect. In 175 cases, the agent produces a correct diagnosis with fewer channels while the full-modality baseline fails, showing that learning what to omit can be as important as learning what to acquire.
