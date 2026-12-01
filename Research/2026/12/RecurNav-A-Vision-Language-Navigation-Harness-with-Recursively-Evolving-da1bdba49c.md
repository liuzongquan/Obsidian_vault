---
title: "RecurNav: A Vision-Language Navigation Harness with Recursively Evolving Spatio-temporal Memory"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 82
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.39306"
tags: ["RecurNav", "视觉语言导航", "时空记忆"]
---

# RecurNav: A Vision-Language Navigation Harness with Recursively Evolving Spatio-temporal Memory

提出RecurNav，为冻结VLM维护时空路线记忆与递归进化经验记忆，OpenNav-100成功率达76%且token更省。

[阅读原文](https://arxiv.org/abs/2611.39306)

## 内容

arXiv:2611.39306v1 Announce Type: cross
Abstract: Reliable vision-language navigation requires tracking instruction progress during execution and using past failures to improve subsequent decisions. We present RecurNav, a training-free navigation harness that combines spatio-temporal route memory with recursively evolving experience memory for a frozen vision-language model (VLM). Within an attempt, route memory organizes task progress, visual history, and local geometry around the active subgoal. Together with measured motion, this memory enables the navigator to assess progress and correct its course during waypoint execution. Across attempts, recursive self-improvement (RSI) distills failed trajectories into conditional lessons and reviews them against the same trajectory observations and event records used for distillation. The harness retrieves relevant cases and lessons to guide verification of subgoal completion and stopping. Unresolved routes are retried with the updated memory, and their latest failures inform the next round of distillation and review. With GPT-6.1-sol, RecurNav achieves 76% success on OpenNav-100 and 67% on a 100-route RxR-CE subset, using 37% fewer tokens than MIP Minimal on RxR-CE. With Qwen3.8-27B, experience-guided retries increase cumulative success on OpenNav-100 about 15%.
