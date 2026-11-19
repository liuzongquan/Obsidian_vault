---
title: "Heave-Ho: Decentralized Long-Horizon Multi-Humanoid Collaboration"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 83
published: "2026-11-19T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.22275"
tags: ["Heave-Ho", "多机器人协作", "HH-Bench"]
---

# Heave-Ho: Decentralized Long-Horizon Multi-Humanoid Collaboration

提出去中心化长程多机器人协同搬运框架 Heave-Ho，结合视觉语言规划器与语音主从协调，可扩展至十台机器人并发布 HH-Bench 基准。

[阅读原文](https://arxiv.org/abs/2611.22275)

## 内容

arXiv:2611.22275v2 Announce Type: replace-cross
Abstract: Collaboration promises to extend humanoid capabilities beyond what individual robots can achieve. However, realizing this potential requires coordinated whole-body interactions, coherent long-horizon planning, and precise synchronization across robots. We introduce Heave-Ho, a decentralized framework for long-horizon collaborative multi-humanoid loco-manipulation. At the low level, we develop a multi-agent post-training framework that adapts a humanoid foundation tracking model to physically coupled interactions between humanoids, enabling coordinated decentralized control from local observations alone. At the high level, we train a vision-language planner and design a speech-based leader-follower coordination mechanism to synchronize decentralized execution without network communication. Trained with two identical humanoids, our system scales to teams of up to ten robots and generalizes to heterogeneous teams without retraining. To benchmark these capabilities, we introduce HH-Bench, comprising 12 tasks involving teams of 2 to 10 humanoids, including heterogeneous teams. Systematic evaluations show that Heave-Ho consistently outperforms baseline methods, while real-world experiments demonstrate robust decentralized collaboration across challenging tasks.
