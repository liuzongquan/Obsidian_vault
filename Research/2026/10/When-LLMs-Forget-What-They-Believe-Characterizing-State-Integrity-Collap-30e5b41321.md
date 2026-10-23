---
title: "When LLMs Forget What They Believe: Characterizing State Integrity Collapse in Long-Horizon Dialogues"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 81
published: "2026-10-23T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.31314"
tags: ["StateTrack-Bench", "状态完整性", "长程对话"]
---

# When LLMs Forget What They Believe: Characterizing State Integrity Collapse in Long-Horizon Dialogues

定义状态完整性崩塌并提出StateTrack-Bench，七个模型快照上88.6%的约束失效属行为漂移而非遗忘，结构化状态锚定可恢复24.4分。

[阅读原文](https://arxiv.org/abs/2610.31314)

## 内容

arXiv:2610.31314v1 Announce Type: cross
Abstract: Large language models can repeat an instruction while failing to keep obeying it. We study this recall-compliance dissociation in long-horizon dialogue and define State Integrity Collapse: a model preserves a stated constraint in memory but stops applying it to later turns. We introduce StateTrack-Bench, a controlled suite of conversations covering numerical, format, role/persona, factual-memory, and logical-rule constraints. Across seven provider-pinned model snapshots and five dialogue-depth probes, strict joint retention ranges from 62.4% to 100.0%, with degradation concentrated in symbolic constraints and in one especially brittle model. A forked recall audit shows that 88.6% of observed failures are behavioral-drift failures rather than ordinary forgetting; excluding the brittle outlier preserves this diagnosis (84.4% of failures). Extended evaluations at depths up to 50 turns confirm that the dissociation persists beyond the core benchmark, while Structured State Anchoring recovers up to 24.4 points on immutable constraints. The results show that reliability cannot be inferred from single-turn instruction following alone; evaluation must track whether remembered constraints remain operational as dialogue state grows. Code and artifacts are available at: https://github.com/xzzvsxd/StateTrack.
