---
title: "The Limits of Information-Flow Control Enforcement for Agentic Systems"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 76
published: "2026-11-10T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.10395"
tags: ["信息流控制", "标签蔓延", "智能体系统"]
---

# The Limits of Information-Flow Control Enforcement for Agentic Systems

在状态化智能体模拟器中量化信息流控制的标签蔓延，发现结构图特征与效用损失相关性最高达0.96。

[阅读原文](https://arxiv.org/abs/2611.10395)

## 内容

arXiv:2611.10395v1 Announce Type: cross
Abstract: Information-flow control (IFC) is a promising approach to enforce policy in agentic AI systems. However, IFC suffers from label creep, a phenomenon where monotonically increasing security labels propagate through a system and progressively limit its utility. Label creep in agentic AI systems can be mitigated using two major strategies: (1) improved system design and (2) label declassification. In this paper, we characterize how far system design alone can mitigate label creep in agentic systems. Specifically, we measure how system topology, scale, and agent composition affect utility loss and security enforcement cost proxies for conservative IFC enforcement in a stateful agentic system simulator. We develop a pipeline to systematically vary these features and measure their impacts on label propagation. Our results demonstrate strong associations between structural graph features and our IFC utility loss metric (up to a Spearman correlation $|\rho|$ of $0.96$) and show that system size and tool allocation substantially affect how labels propagate. These findings identify design choices to reduce IFC utility loss, but they also demonstrate that system design alone cannot fully prevent utility loss due to monotonic label propagation. This motivates the development of label declassification mechanisms that aid these design choices and diminish IFC utility cost.
