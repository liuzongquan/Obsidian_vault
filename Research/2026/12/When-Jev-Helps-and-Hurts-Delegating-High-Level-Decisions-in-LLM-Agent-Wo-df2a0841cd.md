---
title: "When Jev Helps and Hurts: Delegating High-Level Decisions in LLM Agent Workflows"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 82
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.39088"
tags: ["Jev", "Agent工作流", "决策委派"]
---

# When Jev Helps and Hurts: Delegating High-Level Decisions in LLM Agent Workflows

在六个宿主LLM和三个任务上评估Jev委派高层决策，发现收益取决于宿主与工作流，同一决策可能帮助或损害表现。

[阅读原文](https://arxiv.org/abs/2611.39088)

## 内容

arXiv:2611.39088v1 Announce Type: cross
Abstract: Repeated planning and verification make LLM agent workflows costly in inference tokens, even for judgments with few possible answers. Jev, a specialized System One model, can handle such judgments to reduce the host's reasoning burden. Existing application-specific studies leave unclear when delegation benefits different hosts and workflows. We organize ten high-level decision functions and evaluate delegation at selected points across six host LLMs on OfficeQA Pro, ALFWorld, and SpreadsheetBench. \textbf{Jev can narrow capability gaps, but delegation gains depend on the host and workflow.} The same decision can help one host and hurt another, and its effect can reverse across workflows. Even when delegation helps, adding more decisions may not improve performance or save host tokens. These gains may also come from workflow changes rather than Jev's judgments. The key is therefore to choose which decisions Jev should make for each host and workflow. Code is available at https://github.com/0xCavaliers/Jev\_Workflow.
