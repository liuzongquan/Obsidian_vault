---
title: "When Nothing Announces the Change: Derivation-Certificate Memory under Silent Environment Drift"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 79
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.40585"
tags: ["DCM", "环境漂移", "Agent记忆"]
---

# When Nothing Announces the Change: Derivation-Certificate Memory under Silent Environment Drift

提出StaleWorld基准与派生证书记忆DCM，在无信号环境漂移下将检索崩溃从65个百分点限制到10个。

[阅读原文](https://arxiv.org/abs/2611.40585)

## 内容

arXiv:2611.40585v1 Announce Type: new
Abstract: Tool-using language agents rely on cross-episode memory to amortize multi-step exploration, yet external application states mutate between sessions. Prior memory maintenance frameworks assume an explicit change trigger--a new document, version bump, drift event, or user correction. We study silent environment drift, where underlying databases and APIs change between episodes with no external signal. We introduce StaleWorld, a benchmark of 787 executable AppWorld tasks across 3,608 worlds with paired stable/drift arms, audited gold, background noise, global drift, and unseen templates for per-task difference-in-differences ($\mathrm{DiD}$). We propose Derivation-Certificate Memory (DCM), treating stored notes as warranted beliefs backed by read-only premise certificates verified live at read time: DCM-Core (minimal operator certificates), DCM-Auto (opportunistic in-budget LLM-synthesized verifiers under read-only sandboxing and cost gates), and DCM-Repair (witness-guided revision via live premise diffs plus anchor-gated action replay). On 700 covered tasks, retrieval collapses by 65.0 points post-drift ($0.834 \to 0.184$, $\mathrm{DiD}=-0.648$), submitting stale answers on 100.0% of drifted answer episodes with prior memory and committing 143 wrong-target actions. DCM-Core limits loss to 10.0 points ($0.807 \to 0.706$, beating memoryless re-solving at 25.7% lower cost), rejects 100.0% ($537/537$) of stale certificates with 0 stale acceptances, cuts wrong-target actions by $143\times$ ($1$ vs. $143$), and triggers $0/3{,}271$ noise false suspensions. DCM-Repair reaches 0.723 post-drift accuracy across 11 policies and 0.891 on stochastic streams (+19.0 points over TTL at 40%--48% lower cost), while DCM-Auto generalizes zero-prior to 29 unseen templates and results hold in zero-key pools and MoE models.
