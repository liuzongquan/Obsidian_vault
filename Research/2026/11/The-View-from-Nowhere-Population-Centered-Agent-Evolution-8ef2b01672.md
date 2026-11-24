---
title: "The View from Nowhere: Population-Centered Agent Evolution"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 81
published: "2026-11-24T13:00:00+08:00"
link: "https://arxiv.org/abs/2610.36660"
tags: ["PCE", "种群进化", "SWE-bench"]
---

# The View from Nowhere: Population-Centered Agent Evolution

提出种群中心进化PCE，用群体成败与修改历史作为改进证据，SWE-bench Verified达72.1%、Polyglot达96.7%。

[阅读原文](https://arxiv.org/abs/2610.36660)

## 内容

arXiv:2610.36660v3 Announce Type: replace
Abstract: Self-improving AI systems can revise the designs that govern their own behavior. Yet existing approaches center improvement on selected parent agents and their evolutionary experience, leaving the broader population largely underused. We identify a substantial gap between population coverage (i.e., the tasks solved by at least one evolved variant) and the performance of the best individual agent. This gap shows that useful capabilities and diagnostic evidence emerge across the population without being consolidated into its leading agents. These observations motivate the view from nowhere, a principle for agent evolution: an agent should be improved by interpreting its behavior through population-wide patterns of success, failure, and prior self-modification. We instantiate this principle as Population-Centered Evolution (PCE). PCE distils task records and modification histories from the population into a population block, which captures recurring failures, complementary successes, and the effects of previously attempted modifications to guide improvements to a selected parent's harness. Under matched models, initial harnesses, and evolution schedules, PCE achieves 72.1% success on SWE-bench Verified and 96.7% on Polyglot, improving over a strong group-evolution baseline by 3.2 and 5.9 percentage points. Across independent runs, PCE reduces the gap between population coverage and best-agent performance by 30% on SWE-bench and all but closes it on Polyglot. These results suggest that treating the population as evidence, not merely as candidates for selection, provides a complementary principle for agent evolution.
