---
title: "When Does Better Confidence Improve a Knowledge-Graph Audit?"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 77
published: "2026-11-10T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.05877"
tags: ["知识图谱审计", "置信度", "Re-DocRED"]
---

# When Does Better Confidence Improve a Knowledge-Graph Audit?

研究置信度估计如何影响LLM构建知识图谱的预算化审计，在Re-DocRED上比较联合规划与仅事实基线，发现联合规划留下更少错误。

[阅读原文](https://arxiv.org/abs/2611.05877)

## 内容

arXiv:2611.05877v2 Announce Type: replace
Abstract: Confidence estimates guide human review in LLM-built knowledge graphs, but an erroneous shared entity need not be the only reason an incident fact is wrong. We study how this distinction affects budgeted audits, alongside selection headroom and label validity. Modelling non-adaptive auditing as budgeted covering, we characterise the minimal decision-relevant error statistics and bound the regret of scalar-preserving first-order planning by a structural mass $\Delta^{\mathrm{cl}}$. We simulate ideal repair against benchmark-aligned labels for five extraction configurations and two cross-document graphs on Re-DocRED, followed by frozen confirmation on test and replication on 500 hash-selected training documents. An error-rate $\times$ fan-out baseline leaves 3.98-4.74 percentage points more errors than joint planning with the same actions. Independent-block planning also avoids this disadvantage: its held-out point estimates improve on a fact-only scalar baseline by 1.22-1.79 points and are slightly better than the joint model, although the frozen equivalence criterion remains inconclusive. On 300 DWIE training documents, independent and joint plans also outperform fan-out in point estimates, with extractor-dependent gains over fact-only review. For verification, a generic support check improves three of four model-budget configurations on each held-out set. These comparisons motivate evaluating complete-repair probabilities and retaining both fact-only and factorised baselines when choosing an audit model.
