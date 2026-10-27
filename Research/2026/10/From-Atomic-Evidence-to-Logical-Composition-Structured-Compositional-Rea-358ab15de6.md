---
title: "From Atomic Evidence to Logical Composition: Structured Compositional Reasoning over Compound Answer Options"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 78
published: "2026-10-27T12:00:00+08:00"
link: "https://arxiv.org/abs/2608.12836"
tags: ["LOGICAL-SATA", "复合选项", "整数规划"]
---

# From Atomic Evidence to Logical Composition: Structured Compositional Reasoning over Compound Answer Options

把复合选项分解为原子判断并用算子约束整数规划组合，Macro-F1由48.3提至77.0。

[阅读原文](https://arxiv.org/abs/2608.12836)

## 内容

arXiv:2608.12836v2 Announce Type: replace
Abstract: Large language models often fail when answer options require combining atomic judgments under explicit logical operators, even when they judge the individual atoms correctly. We study compound options connected by AND, OR, and NEITHER/NOR, introducing a framework that decomposes each option into atomic answers and scores contrastive hypotheses about each one, so the model never sees a compound option. An operator-constrained integer linear program then composes the calibrated scores into a single prediction. We evaluate on LOGICAL-COMMONSENSEQA and introduce LOGICAL-SATA, a reading-comprehension benchmark derived from SATA-Bench. Our framework improves Macro-F1 from 48.3 to 77.0 on the human-validated LOGICAL-COMMONSENSEQA split and from 47.6 to 75.6 on LOGICAL-SATA, with the largest gains on NEITHER/NOR.
