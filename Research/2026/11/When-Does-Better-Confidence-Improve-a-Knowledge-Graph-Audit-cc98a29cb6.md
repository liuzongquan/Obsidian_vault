---
title: "When Does Better Confidence Improve a Knowledge-Graph Audit?"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 76
published: "2026-11-05T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.05877"
tags: ["知识图谱审计", "置信度", "可修复性"]
---

# When Does Better Confidence Improve a Knowledge-Graph Audit?

研究置信度提升何时改善知识图谱审计，提出可修复性与选择余量分析并给出误差界。

[阅读原文](https://arxiv.org/abs/2611.05877)

## 内容

arXiv:2611.05877v1 Announce Type: new
Abstract: Confidence estimates guide human review in LLM-built knowledge graphs, but better error prediction can yield little improvement in an audit. We study this gap through repairability, selection headroom and label validity. Modelling non-adaptive auditing as budgeted covering, we characterise the minimal decision-relevant error statistics and bound the regret of scalar-preserving first-order planning by a structural mass $\Delta^{\mathrm{cl}}$. We simulate ideal repair against benchmark-aligned labels for five extraction configurations and two cross-document graphs on Re-DocRED, followed by frozen confirmation on test and replication on 500 hash-selected training documents. On the held-out cross-document graphs, an error-rate $\times$ fan-out queue leaves 3.98-4.74 percentage points more errors than a joint model with the same actions. By comparison, opening shared actions for that joint planner reduces residual errors by 0.89-1.43 points relative to its own fact-only plans, in point estimates. Equivalence between joint and independent-block models remains inconclusive. Generic LLM verification improves three of four model-budget configurations on each held-out set. LLM adjudication identifies possible benchmark omissions.
