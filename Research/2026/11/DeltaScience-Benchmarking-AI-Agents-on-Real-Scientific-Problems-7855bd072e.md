---
title: "DeltaScience: Benchmarking AI Agents on Real Scientific Problems"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 78
published: "2026-11-30T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.35868"
tags: ["DeltaScience", "科学Agent", "基准"]
---

# DeltaScience: Benchmarking AI Agents on Real Scientific Problems

论文推出DeltaScience科学Agent评测平台，v1.0含65个私有任务，GPT-6.2 Astra配Codex以61.3分居首，可靠性仍明显滞后于上限。

[阅读原文](https://arxiv.org/abs/2611.35868)

## 内容

arXiv:2611.35868v1 Announce Type: new
Abstract: AI agents are moving from static recall toward autonomous scientific workflows, yet most benchmarks test isolated QA or code snippets and cannot verify whether deliverables pass scientific acceptance. We introduce DeltaScience, an open evaluation platform for large models and AI agents in real scientific scenarios, dedicated to connecting frontier scientific discovery with real-world industrial R&D and testing AI scientific capability on problems that truly matter, turning capability gains into retestable scientific increments ($\delta$). DeltaScience uses a three-layer decoupled governance architecture: the non-profit DeltaScience Benchmark sets acceptance standards and versioned releases; Playground runs open task submissions, authoring competitions, and incentives; and Bohrium provides isolated sandboxes and compute infrastructure.
DeltaScience v1.0 comprises 65 private tasks across 7 discipline groups, 35 subfields, and 4 task types (44.6% cross-group). Eleven versioned Model + Harness configurations run five isolated trials per task (3,575 runs), yielding six findings: (1) GPT-6.2 Astra + Codex leads at 61.3 (95% CI [51.3, 70.6]), ahead of GPT-6.2 Sol + Codex (56.0), Qwen4-Max + Qoder (44.0), Kimi K3.1 Pro + Kimi Code (40.5), and HY4 + DSH (38.3), with 45/55 pairs separated; (2) reliability lags ceiling--even #1 drops from pass@5 = 60.0% to pass^5 = 49.2%, and 61.1% of cells never pass; (3) task difficulty explains 52.3% of variance, while swapping the harness on HY4 (+11.0, [+6.7, +15.4]) outweighs swapping models; (4) inter-agent correlation averages 0.60, while Best-of-11 Oracle (69.6, +8.4) shows complementarity alongside 6 unsolved tasks; (5) runtime correlates negatively with accuracy ($\rho = -0.56$); and (6) Qwen4-Max + Qoder (41.8) leads GPT-6.2 (34.5--36.4) on Tool-Use & Planning.
