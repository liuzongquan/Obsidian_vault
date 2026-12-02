---
title: "Agents Are Systems, Not Models: Rethinking Agentic Evaluation"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 80
published: "2026-12-02T13:00:00+08:00"
link: "https://arxiv.org/abs/2610.01618"
tags: ["Agent评测", "配置空间", "可复现性"]
---

# Agents Are Systems, Not Models: Rethinking Agentic Evaluation

以四任务全因子实验表明Agent应按可配置系统评测，同配置重跑有42%会改变是否完成。

[阅读原文](https://arxiv.org/abs/2610.01618)

## 内容

arXiv:2610.01618v2 Announce Type: replace
Abstract: Agent evaluations increasingly go beyond a single success rate, reporting metrics such as cost, consistency, and robustness. Yet they typically treat the agent itself as fixed. In practice, an agent is a configurable system: users decide what to tell it, how long to let it run, and which model to use, and each of these choices can change how well and how consistently it performs. To study these choices, we build a testbed of four scientific tasks in which a coding agent must find and correctly operate a published specialist model. We vary five parts of the agent's configuration in a full factorial design: task information, reasoning, self-verification, time budget, and backbone model. We find that a single run is not a reliable measure of a configuration: rerunning the same configuration changes whether the agent even finishes in 42% of configurations, and about five repeated runs are needed to compare configurations reliably. Across our main experiments, the information provided to the agent has the largest effect, exceeding both time budget and model size, while also reducing cost and improving calibration. Configuration choices also interact: additional time helps only when the agent has sufficient information or a capable enough model to use it. Finally, a trajectory-based taxonomy of agent behavior reveals that prompting an agent to verify its answer has little effect on its verification behavior, whereas providing a dedicated verification tool changes that behavior substantially. These results suggest that agents should be evaluated as configurable systems, and that some desired behaviors are more effectively enabled at the system level than requested through prompting. We release the benchmark and more than 18,000 agent trajectories.
