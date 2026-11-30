---
title: "Stage by Stage: Coordinating Vision-Language-Action Policy and Code-as-Policy for Long-Horizon Manipulation"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 80
published: "2026-11-30T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.35981"
tags: ["STAGE", "VLA策略", "长程操作"]
---

# Stage by Stage: Coordinating Vision-Language-Action Policy and Code-as-Policy for Long-Horizon Manipulation

提出STAGE框架协调VLA策略与代码策略，用于长程机器人操作的分阶段执行。

[阅读原文](https://arxiv.org/abs/2611.35981)

## 内容

arXiv:2611.35981v1 Announce Type: cross
Abstract: Hierarchical embodied agents for long-horizon manipulation increasingly leverage vision-language models (VLMs) to coordinate pretrained vision-language-action (VLA) policies and Code-as-Policy programs. However, executor reassignment can be coupled with objective transitions, and execution context can become inconsistent across handoffs, limiting fine-grained collaboration within an unfinished objective. We introduce STAGE, an execution framework built on global-local coordination and selective context retention. The VLM planner specifies stages based on observed task progress, each defined by a fixed instruction and a completion criterion. It determines whether to continue the current stage, advance to a new stage, or initiate a recovery stage. Within each stage, the VLM planner coordinates interleaved VLA and code execution at a shared observation interval measured in action steps. STAGE preserves VLA context across executor handoffs within a stage and reinitializes it from the current observation at stage transitions. Experiments on RoboCasa365 and LIBERO-PRO demonstrate that STAGE combines the complementary strengths of VLA policies and code-as-policy programs, outperforming standalone executors and strong agentic baselines. STAGE also achieves performance competitive with recursive self-improvement methods without relying on prior target-task exploration or the resulting memory. Further analysis highlights its potential for coordinating execution across coupled goals.
