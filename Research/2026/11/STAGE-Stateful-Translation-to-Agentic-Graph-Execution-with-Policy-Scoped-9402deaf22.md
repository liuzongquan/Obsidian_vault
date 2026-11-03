---
title: "STAGE: Stateful Translation to Agentic Graph Execution with Policy-Scoped Context and Deterministic Control"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 80
published: "2026-11-03T13:00:00+08:00"
link: "https://arxiv.org/abs/2608.22538"
tags: ["STAGE", "企业工作流", "确定性编排"]
---

# STAGE: Stateful Translation to Agentic Graph Execution with Policy-Scoped Context and Deterministic Control

提出融合类型化任务节点、共享执行记忆与确定性编排的框架STAGE，在18组基准-模型对比中三次全通过率提升7.5至66个百分点。

[阅读原文](https://arxiv.org/abs/2608.22538)

## 内容

arXiv:2608.22538v3 Announce Type: replace
Abstract: Enterprise agents are expected to deliver correct and consistent outcomes while executing complex procedures, adhering to governing policies, and operating within practical resource budgets. We present \textsc{Stage}, an integrated execution framework combining typed task nodes, shared execution memory, document tools, and deterministic orchestration. We evaluate \textsc{Stage} on SOP-Bench Referral Abuse, the Retail and Telecom domains of $\tau^2$-bench, and two proprietary banking workflows, Smart Dispute and Paystub Fraud Detection. Using the same underlying model in each comparison, \textsc{Stage} improves single-run success and repeated-run reliability over the baseline in all 18 benchmark--model pairs. Success across all three runs (\(\mathrm{Pass}^{3}\)) increases by 7.5--66.0 percentage points. Fixed-graph ablations demonstrate the contributions of localized policy context and coordinator-owned routing. Further analysis of Smart Dispute shows improved coverage of required operations across procedure lengths. These findings show that integrating local reasoning, persistent state, and procedural control can improve reliable enterprise workflow completion without changing the underlying model.
