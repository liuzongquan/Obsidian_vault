---
title: "Remember, Replay, Adapt: Learning from Past Experience in Online Vision-and-Language Navigation"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 79
published: "2026-11-17T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.19901"
tags: ["R2A", "在线VLN", "经验回放"]
---

# Remember, Replay, Adapt: Learning from Past Experience in Online Vision-and-Language Navigation

R2A受情景记忆启发，在线VLN中复用成功与失败经验，并通过先验锚定适应稳定策略更新。

[阅读原文](https://arxiv.org/abs/2611.19901)

## 内容

arXiv:2611.19901v1 Announce Type: new
Abstract: Existing feedback-based methods for online vision-and-language navigation (VLN) primarily learn from current episode outcomes, leaving previously acquired feedback underutilized. Inspired by human episodic memory, we propose R2A, an online VLN adaptation framework that continually reuses successful and failed navigation experiences for policy learning. Specifically, Success-Failure Memory (SFM) retains successful and failed navigation episodes with acquired feedback and retrieves task-relevant experiences based on incoming instructions, enabling historical feedback to guide subsequent navigation. Prior-Anchored Adaptation (PAA) learns from these experiences by reinforcing successful trajectories and suppressing failed ones relative to a frozen pretrained policy, while regularizing behavioral drift. Together, these modules enable continual feedback reuse and stable policy adaptation without source-domain data or expert supervision. Extensive experiments across three benchmarks, REVERIE, R2R, and R2R-CE, and five navigation backbones demonstrate consistent performance gains. On the REVERIE validation unseen split, R2A improves DUET's SR from 46.98% to 69.84% and SPL from 33.73% to 50.98%.
