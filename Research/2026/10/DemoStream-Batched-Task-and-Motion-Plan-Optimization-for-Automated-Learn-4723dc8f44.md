---
title: "DemoStream: Batched Task-and-Motion-Plan Optimization for Automated Learning from Demonstration"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 80
published: "2026-10-17T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.22020"
tags: ["DemoStream", "TAMP", "行为克隆"]
---

# DemoStream: Batched Task-and-Motion-Plan Optimization for Automated Learning from Demonstration

DemoStream用批量任务与运动规划采样优化示范质量，真机每小时采集66条示范并提升行为克隆成功率。

[阅读原文](https://arxiv.org/abs/2610.22020)

## 内容

arXiv:2610.22020v1 Announce Type: cross
Abstract: Learning from demonstration is an effective strategy for endowing robots with manipulation capabilities but requires training on datasets comprised of massive amounts of demonstrations. Existing demonstration collection approaches either require constant human involvement, for example, via teleoperation or are specialized for a single task. Task and Motion Planning (TAMP) systems are able to autonomously solve and therefore generate demonstrations for general-purpose tasks; however, learning from their demonstrations has proven difficult due to multi-modality in their solutions. In this work, we build on recent work leveraging GPU acceleration for TAMP and propose DemoStream, a TAMP system that optimizes demonstration quality in order to improve behavior cloning success rates. First, we introduce batched TAMP sampling operations along with a new TAMP algorithm that correspondingly performs batched constraint satisfaction in order to explore many solutions in parallel. We conduct simulation experiments ablating different action spaces, cost functions, and batch sizes to analyze the effect of these choices on downstream policy success rates. Finally, we show that we can leverage the safety guarantees of TAMP to directly collect real-world demonstrations at an average rate of 66 demos per hour. See our website for policy rollout videos: demostream.github.io.
