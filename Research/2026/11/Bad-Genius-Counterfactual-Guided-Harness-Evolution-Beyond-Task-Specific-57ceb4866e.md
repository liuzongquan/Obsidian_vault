---
title: "Bad Genius: Counterfactual-Guided Harness Evolution Beyond Task-Specific Shortcuts"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 78
published: "2026-11-19T13:00:00+08:00"
link: "https://arxiv.org/abs/2609.18366"
tags: ["CHASE", "Agent Harness", "SWE-Bench Pro"]
---

# Bad Genius: Counterfactual-Guided Harness Evolution Beyond Task-Specific Shortcuts

提出CHASE反事实Harness搜索，检验Agent性能提升是否依赖基准格式捷径，在SWE-Bench Pro上验证。

[阅读原文](https://arxiv.org/abs/2609.18366)

## 内容

arXiv:2609.18366v4 Announce Type: replace
Abstract: An optimized agent harness can improve on held-out tasks by relying on formatting conventions that those tasks share with the rest of the benchmark. We introduce Counterfactual Harness Search and Evolution (CHASE) to test whether harness improvements survive changes to the evaluation protocol. A Proposer edits the harness around a fixed foundation model. A Challenger then searches for a protocol change that preserves the tasks but reduces the updated harness's gain over the initial harness. Executable checks test whether the transformation preserves task semantics. If the gain loss is confirmed on held-out tasks, CHASE adds the transformation to an archive that constrains subsequent harness updates. We give conditions under which this finite archive bounds the gain loss on an ideal benchmark with shortcuts removed. We evaluate CHASE on Syn-Ledger, OfficeQA, FinanceBench, and SWE-Bench Pro V2. On Syn-Ledger, removing the known shortcuts yields 38.30% accuracy for CHASE and 18.27% for HarnessEvolve. On the 21 certification tasks from SWE-Bench Pro V2 HARD-51, changing the issue formatting and tool-output field order reduces HarnessEvolve's gain over the initial harness from 8.57 to 3.81 percentage points. The final CHASE harness retains 10.48 points of its 11.43-point gain under the same change.
