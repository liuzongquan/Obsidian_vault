---
title: "Interpreting at Write Time: A Policy Ablation for Multi-Goal Agent Memory"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 79
published: "2026-11-03T13:00:00+08:00"
link: "https://arxiv.org/abs/2610.02897"
tags: ["Agent记忆", "写入策略", "多目标"]
---

# Interpreting at Write Time: A Policy Ablation for Multi-Goal Agent Memory

比较面向多目标的Agent记忆三种写策略，发现按目标分别摘要再合并读取在相关性、完整性、准确性上最优。

[阅读原文](https://arxiv.org/abs/2610.02897)

## 内容

arXiv:2610.02897v2 Announce Type: replace
Abstract: A long-running assistant cannot keep everything it has seen, so it summarises. Summarising is not neutral: what is kept depends on what the record is for, and the choice is made once, before anyone knows which of the user's goals will ask. We ask what a memory should summarise for when it serves several standing goals at once. Three write policies answer differently: summarise with no goal in view, write one summary covering every goal, or write one summary per goal and read them together. We compare them with five models, two short event streams and one LLM judge, holding the read step fixed. Answers from different goal stores overlap less than answers from one store on two runs, so the goals do pull apart. Per-goal summaries read together scored highest. They beat the all-goal summary on relevance, completeness and accuracy, but the neutral one only on relevance and completeness, and at matched answer length only on relevance. The all-goal summary scored below the neutral one, which had a quarter of its budget. A single goal store served its own goal's queries better than the other goal stores, but not better than the neutral summary.
