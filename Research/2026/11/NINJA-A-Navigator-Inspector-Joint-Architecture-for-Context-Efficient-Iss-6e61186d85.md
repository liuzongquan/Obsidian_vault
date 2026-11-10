---
title: "NINJA: A Navigator-Inspector Joint Architecture for Context-Efficient Issue Localization"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 76
published: "2026-11-10T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.10027"
tags: ["NINJA", "问题定位", "智能体微调"]
---

# NINJA: A Navigator-Inspector Joint Architecture for Context-Efficient Issue Localization

提出导航-检查双角色分层架构NINJA做代码问题定位，微调后Qwen3-Coder-30B超过Claude-Haiku-4.5。

[阅读原文](https://arxiv.org/abs/2611.10027)

## 内容

arXiv:2611.10027v1 Announce Type: cross
Abstract: Recent advances in agent-based methods have demonstrated strong promise for issue localization, a critical prerequisite for software issue resolution. However, most existing agent-based methods rely on a single agent with a growing context, where long-context accumulation compresses the effective reasoning space. Meanwhile, the flat exploration structure hinders the balance between file-level breadth and function-level depth. To address these limitations, we propose NINJA, a hierarchical Navigator-Inspector Joint Architecture for context-efficient issue localization. NINJA decomposes repository exploration into global navigation and local inspection: the navigator maintains the global search state, performs file-level search, and dispatches selected entry files, while inspectors independently conduct function-level exploration around the assigned files in separate contexts. Through multi-round interactions, inspectors return suspicious locations as feedback, and the navigator updates the global state to decide whether to continue exploration or finalize localization. This hierarchical design balances file-level breadth with function-level depth, while independent inspector contexts prevent local exploration traces from accumulating in a single growing context. To further strengthen both global coordination and local exploration, we introduce a two-stage agentic fine-tuning strategy. Extensive experiments across multiple benchmarks and LLM backbones show that NINJA consistently outperforms competitive baselines. Notably, after fine-tuning, Qwen3-Coder-30B-A3B-Instruct surpasses the strong closed-source Claude-Haiku-4.5 model. Our code is available at https://github.com/wantbook-book/NINJA.
