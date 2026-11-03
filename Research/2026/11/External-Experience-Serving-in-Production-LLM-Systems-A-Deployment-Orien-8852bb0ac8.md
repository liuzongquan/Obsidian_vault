---
title: "External Experience Serving in Production LLM Systems: A Deployment-Oriented Study of Quality-Cost Trade-offs"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 76
published: "2026-11-03T13:00:00+08:00"
link: "https://arxiv.org/abs/2606.11806"
tags: ["经验注入", "选择性检索", "成本权衡"]
---

# External Experience Serving in Production LLM Systems: A Deployment-Oriented Study of Quality-Cost Trade-offs

在生产审核场景研究外部经验注入的服务策略，发现选择性检索优于全局注入。

[阅读原文](https://arxiv.org/abs/2606.11806)

## 内容

arXiv:2606.11806v2 Announce Type: replace
Abstract: Production LLM systems accumulate reusable operational experience, but the practical deployment issue is not merely whether such experience can help. It is how different serving strategies trade off quality against online cost under realistic constraints. Injecting external experience can improve task quality, yet it also increases prompt burden, latency, and serving pressure. We study \textit{external experience serving} as a deployment-oriented quality-cost trade-off problem. We evaluate this question in a real production moderation setting, with tool-use and GPQA as supporting contrast tasks that expose different output-cost regimes. We compare no-experience baselines, random experience controls, global prompt injection, and retrieval-based selective injection, and analyze both task quality and serving cost. The results show that, once experience becomes case-dependent, selective retrieval provides a stronger operating point than unconditional global injection. They further show that retrieval quality matters more than simply increasing Top-$K$, and that the same serving policy can exhibit substantially different cost-benefit profiles across short-output and decode-heavy regimes. These findings suggest that external experience is best treated as a selective, cost-aware serving decision rather than as a universal add-on. Overall, in the settings studied here, external experience pays off only when both the serving interface and the task-specific cost structure make its quality gains worth the online cost.
