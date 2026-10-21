---
title: "Plausible Future, Wrong Choice: Steering World-Action Models toward Intended Future"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 78
published: "2026-10-21T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.28431"
tags: ["TaskWAM", "世界动作模型", "阶段混淆"]
---

# Plausible Future, Wrong Choice: Steering World-Action Models toward Intended Future

提出阶段感知闭环框架TaskWAM，用模式token与状态token构成结构化任务状态以缓解长程操作中的阶段混淆，并发布多阶段操作基准StageBench，支持跨架构即插即用迁移。

[阅读原文](https://arxiv.org/abs/2610.28431)

## 内容

arXiv:2610.28431v1 Announce Type: cross
Abstract: World-Action Models (WAMs) have emerged as a promising paradigm for embodied generalist policies by jointly modeling future world evolution and robot actions across diverse manipulation tasks. However, representing diverse futures is only the first step: a capable WAM must also generate futures that match the requirements of the current task and execution progress. In long-horizon manipulation where similar observation-action segments occur across different tasks and stages, existing approaches may generate locally plausible yet misdirected rollouts to drift toward wrong task stage, i.e., a phenomenon we term Stage Confusion. To address this problem, we propose TaskWAM, a closed-loop, stage-aware framework that represents fine-grained task requirements with Mode Tokens and tracks execution progress with State Tokens, forming a structured task state to steer world--action generation toward intended future. We further introduce StageBench, a controlled multi-stage manipulation benchmark with parameterized stage variations and automated evaluation.Extensive experiments on both simulation benchmarks and real-world tasks demonstrate that TaskWAM effectively reduces confusion and achieves competitive performance with state-of-the-art methods. Moreover, TaskWAM provides strong plug-and-play transfer across heterogeneous WAM architectures and robot embodiments, including single-arm robots, dual-arm grippers, dexterous hands, and humanoid robots.
