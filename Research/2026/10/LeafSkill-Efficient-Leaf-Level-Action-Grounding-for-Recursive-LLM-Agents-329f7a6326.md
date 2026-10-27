---
title: "LeafSkill: Efficient Leaf-Level Action Grounding for Recursive LLM Agents"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 74
published: "2026-10-27T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.32412"
tags: ["LeafSkill", "动作接地", "Robotouille"]
---

# LeafSkill: Efficient Leaf-Level Action Grounding for Recursive LLM Agents

论文提出 LeafSkill 外部复用层，用 1.7B 选择器复用叶子级动作接地经验，Robotouille 上完成 137 项对 121 项，并减少约 14% token 与调用。

[阅读原文](https://arxiv.org/abs/2610.32412)

## 内容

arXiv:2610.32412v1 Announce Type: new
Abstract: Recursive large language model (LLM) agents solve long-horizon tasks through decomposition, execution, and environmental feedback. Yet after producing an atomic subtask, they often invoke the same large model again to translate a familiar instruction into an executable action. We observe that high-level planning is task-specific, whereas leaf-level action grounding recurs across tasks and can be checked against environment-admitted actions. We introduce LeafSkill, an external reuse layer that retrieves semantically related grounding experience, binds action templates to current objects and admissible actions, and uses a lightweight 1.7B selector to choose a bound action or defer the unchanged subtask to the original agent. Skills remain outside the model parameters, allowing a frozen selector to use post-training additions. Under lexical and syntactic paraphrases, exact matching retrieves none of the reference actions, while semantic retrieval preserves 96.0% and 97.0% candidate coverage; the frozen selector adopts 97.34% of unseen skill types. On an independent confirmation set of 200 Robotouille tasks, LeafSkill completes 137 tasks versus 121 for ReCAP (68.5% vs. 60.5%, exact McNemar p=.0259). On the 106 tasks completed by both, it reduces Qwen3.5-27B tokens by 14.42% and calls by 14.08%. A separate held-out repeat yields a consistent 9.0-point success gain and 18.98% token reduction. Reusable leaf grounding can thus improve task completion while reducing host-model inference without replacing high-level planning.
