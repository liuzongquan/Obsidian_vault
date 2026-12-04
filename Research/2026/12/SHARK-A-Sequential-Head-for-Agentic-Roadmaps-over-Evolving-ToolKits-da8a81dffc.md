---
title: "SHARK: A Sequential Head for Agentic Roadmaps over Evolving ToolKits"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 79
published: "2026-12-04T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.05225"
tags: ["SHARK", "工具规划", "免回放适配"]
---

# SHARK: A Sequential Head for Agentic Roadmaps over Evolving ToolKits

SHARK与执行器共享冻结主干并输出可执行路线图，持续BFCL流上AULC提升7.74点。

[阅读原文](https://arxiv.org/abs/2612.05225)

## 内容

arXiv:2612.05225v1 Announce Type: new
Abstract: Function-calling large language model (LLM) agents must plan dependencies across tools and adapt each call to intermediate observations. Existing planners are usually trained separately from the executor. Their plans can be structurally valid yet difficult for the target model to execute. Toolkits also evolve after deployment, but planner updates often require retraining, replay, or growing textual memory. We introduce SHARK, an executor-grounded planner that shares the target model's frozen backbone. During training, SHARK retains teacher-proposed routes with positive target-executor outcomes and fits them with a compact sequential head. During inference, the head provides a non-binding roadmap before execution. The native LM head still generates arguments and revises actions from tool observations. This shared-backbone design removes the need for a separate planner LM. Recursive sufficient-statistic updates incorporate new tools without storing previous tasks. Across three executor families and two tool-use benchmarks, SHARK leads five of six settings and outperforms the strongest baseline by up to 6.64 percentage points. On a continual BFCL stream, SHARK improves AULC by 7.74 points over the strongest baseline without replay. Crossed planner-executor analysis confirms that useful planning depends on whether the executor can realize the roadmap. SHARK therefore provides executor-compatible global guidance and replay-free adaptation for evolving multi-tool agents.
