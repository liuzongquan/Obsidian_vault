---
title: "Causal Memory Policy: Making Memory Utility Identifiable by Intervening on Retrieval"
source: "arXiv Papers(cs.AI)"
category: "学术研究"
score: 83
published: "2026-10-10T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.02070"
tags: ["CMP", "记忆效用", "检索干预"]
---

# Causal Memory Policy: Making Memory Utility Identifiable by Intervening on Retrieval

提出因果记忆策略CMP，通过干预检索识别记忆效用，将记忆区分AUC从0.54提至0.66。

[阅读原文](https://arxiv.org/abs/2610.02070)

## 内容

arXiv:2610.02070v3 Announce Type: replace
Abstract: Memory-augmented large language models must decide which memories to retain, and recent systems do so by estimating each memory's effect on task performance. However, these estimates rely entirely on retrieved memories. When a memory is never retrieved, store-level interventions produce identical outcomes, leaving its utility unidentified. This is a retrieval-level positivity violation, invisible to diagnostics that examine only memory operations. We introduce Causal Memory Policy (CMP), a causal framework that restores identification by intervening on retrieval itself, reserving a fixed number of context slots for memories sampled with known propensities. CMP estimates memory utility by self-normalized inverse propensity weighting under a balanced assignment design. We prove the causal factorization of memory utility through retrieval, the unbiasedness and exact variance of the estimator, and the optimal decision rule under irreversible operations. Empirically, identification fails for 54% of required memories on LongMemEval and 67% on LoCoMo, and the failure persists in a deployed memory system. CMP improves discrimination between required and non-required memories from 0.54 to 0.66 AUC. Finally, we show that identified memory utility alone is insufficient for retention decisions: per-query utility reaches 0.78 AUC on the query for which it is estimated, yet no aggregation available to a retention policy predicts a memory's value on unseen queries. Code is available at: https://anonymous.4open.science/r/cmp-release-D0C3/.
