---
title: "PRISM: Persistent Recursive Implicit Stream Memory for Gaming VLA"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 82
published: "2026-12-02T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.01586"
tags: ["PRISM", "游戏VLA", "流记忆"]
---

# PRISM: Persistent Recursive Implicit Stream Memory for Gaming VLA

提出PRISM记忆增强VLA框架，用递归记忆Former压缩长视觉历史；在MCU All达59.0%、MineDojo达44.5%成功率。

[阅读原文](https://arxiv.org/abs/2612.01586)

## 内容

arXiv:2612.01586v1 Announce Type: new
Abstract: Vision-language-action (VLA) agents in 3D games need to retain past cues and track task progress, yet processing long visual histories increases latency and hinders real-time control. Existing approaches struggle to preserve this history in compact representations that can be updated continuously. Inspired by human memory's selective retention and forgetting across timescales, we present PRISM (Persistent Recursive Implicit Stream Memory), a memory-augmented VLA framework for real-time game control. Its Recursive Memory-Former (ReMe-Former) uses task instructions and stored memory to encode observations and executed actions into latent memory tokens. With GRU-style gated updates, short-term memory frequently incorporates new evidence, while long-term memory consolidates the short-term state less frequently to retain earlier events and task progress. Through multigranular history QA from gameplay videos, ReMe-Former learns task-conditioned compression and selective recurrent updates to maintain persistent implicit memory. Experiments show that PRISM achieves 59.0% success on MCU All and 44.5% on MineDojo, exceeding the strongest baselines, and leads on other in-domain tasks and OOD evaluation, highlighting the value of our stream memory. The project page is at https://teacher-tom.github.io/prism/.
