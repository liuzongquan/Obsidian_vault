---
title: "CounselPlex: A Stressor-Aware Full-Duplex Counseling Model"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 76
published: "2026-12-04T13:00:00+08:00"
link: "https://arxiv.org/abs/2610.32702"
tags: ["CounselPlex", "心理咨询", "全双工"]
---

# CounselPlex: A Stressor-Aware Full-Duplex Counseling Model

提出压力源感知全双工咨询框架CounselPlex，在倾听时更新并注入压力源状态，LLM评审显示咨询质量与接地提升。

[阅读原文](https://arxiv.org/abs/2610.32702)

## 内容

arXiv:2610.32702v1 Announce Type: cross
Abstract: Full-duplex speech models can listen and speak at the same time, enabling natural, low-latency interaction. In counseling, however, these models often focus on the latest utterance and lose track of the seeker's underlying problem. We call this failure Stressor Blindness. We propose CounselPlex, a stressor-aware full-duplex framework that uses two operations. CounselPlex updates a short stressor state during seeker silence and injects this state into positions while listening. We also introduce RoPE Position Shift Augmentation (RPSA), which broadens positional coverage during training and improves performance at longer turn depths in our evaluation. LLM-judge evaluations show improved counseling quality and stressor grounding over strong baselines.
