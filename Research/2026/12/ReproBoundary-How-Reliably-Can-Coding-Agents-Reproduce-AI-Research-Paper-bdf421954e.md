---
title: "ReproBoundary: How Reliably Can Coding Agents Reproduce AI Research Papers?"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 74
published: "2026-12-03T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.03381"
tags: ["论文复现", "编码Agent", "任务基准"]
---

# ReproBoundary: How Reliably Can Coding Agents Reproduce AI Research Papers?

ReproBoundary用47个论文复现任务评测编码Agent，423次长程运行仅23.9%达执行成功标准。

[阅读原文](https://arxiv.org/abs/2612.03381)

## 内容

arXiv:2612.03381v1 Announce Type: new
Abstract: Whether coding agents can reliably reproduce published research remains unclear. Evaluating this ability requires jointly verifying faithful experimental execution and result validity under resource constraints. We introduce ReproBoundary, a benchmark of 47 paper-reproduction tasks from seven AI conferences, constructed through a human-LLM-assisted pipeline that fixes execution requirements, resource budgets, and evaluation protocols. We verify required stages from execution traces and independently recompute metrics from submitted outputs using frozen evaluators. Our evaluation covers execution success, performance gap, runtime, token usage, and safety, complemented by a pilot-informed taxonomy for diagnosing failures across workflow stages. Across 423 long-horizon runs spanning nine model-agent configurations and five base models, only 23.9% meet our execution success criteria, with execution emerging as the primary bottleneck and safety violations confirmed in 16.9% of assessable runs.
