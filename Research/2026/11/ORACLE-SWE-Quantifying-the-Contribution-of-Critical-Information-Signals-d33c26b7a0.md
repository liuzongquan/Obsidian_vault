---
title: "ORACLE-SWE: Quantifying the Contribution of Critical Information Signals on SWE Agents"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 76
published: "2026-11-17T13:00:00+08:00"
link: "https://arxiv.org/abs/2604.07789"
tags: ["ORACLE-SWE", "SWE智能体", "信息信号"]
---

# ORACLE-SWE: Quantifying the Contribution of Critical Information Signals on SWE Agents

系统量化复现测试、编辑位置、执行上下文等信息信号对仓库级SWE任务成功率的贡献与差距。

[阅读原文](https://arxiv.org/abs/2604.07789)

## 内容

arXiv:2604.07789v4 Announce Type: replace-cross
Abstract: Recent advances in Language Model (LM) agents have increasingly focused on repository-level software engineering (SWE) tasks, leading to various agentic workflows, training methods and failure analysis. Interestingly, rather than directly generating or evaluating edit patches, these approaches first examine and improve intermediate information signals collected during agent exploration, including Reproduction Test, Regression Test, Edit Location, Execution Context, and API Usage. Although different studies examine different subsets of these signals, no work has systematically compared their relative effectiveness in improving final task success or measured the remaining space for improvement in each signal. To address this gap, this work quantifies the contributions of both oracle and agent-extracted signals to final task success and measures the gap between current agent-found signals and their oracle counterparts. We hope our findings could suggest future research emphasis in SWE agents. We release our source code and oracle-signal dataset as a reusable methodology to benefit future signal analysis of SWE agents.
