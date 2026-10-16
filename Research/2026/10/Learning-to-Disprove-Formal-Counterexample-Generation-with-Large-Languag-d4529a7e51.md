---
title: "Learning to Disprove: Formal Counterexample Generation with Large Language Models"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 83
published: "2026-10-15T12:00:00+08:00"
link: "https://arxiv.org/abs/2603.19514"
tags: ["反例生成", "Lean 4", "数学推理"]
---

# Learning to Disprove: Formal Counterexample Generation with Large Language Models

提出形式化反例生成任务，用符号变异策略构造训练任务并在Lean 4中自动验证，多奖励专家迭代提升反例生成与定理证明能力。

[阅读原文](https://arxiv.org/abs/2603.19514)

## 内容

arXiv:2603.19514v2 Announce Type: replace
Abstract: Mathematical reasoning demands two critical, complementary skills: constructing rigorous proofs for true statements and discovering counterexamples that disprove false ones. However, current AI efforts in mathematics focus almost exclusively on proof construction, often neglecting the equally important task of finding counterexamples. In this paper, we address this gap by fine-tuning large language models (LLMs) to reason about and generate counterexamples. We formalize this task as formal counterexample generation, which requires LLMs not only to propose candidate counterexamples but also to produce formal proofs that can be automatically verified in the Lean 4 theorem prover. To enable effective learning, we introduce a symbolic mutation strategy that constructs candidate counterexample-generation tasks by systematically extracting theorems and removing selected hypotheses. Together with curated datasets, this strategy enables a multi-reward expert iteration framework that substantially enhances both the effectiveness and efficiency of training LLMs for counterexample generation and theorem proving. Experiments on three newly collected benchmarks validate the advantages of our approach, showing that the mutation strategy and training framework yield substantial performance gains.
