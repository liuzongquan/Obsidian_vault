---
title: "Phantom Paradoxes: Language Models Treat Unresolved Circular Truth Dependence as Contradiction"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 77
published: "2026-12-04T13:00:00+08:00"
link: "https://arxiv.org/abs/2604.12128"
tags: ["幻影悖论", "循环指称", "自指"]
---

# Phantom Paradoxes: Language Models Treat Unresolved Circular Truth Dependence as Contradiction

发现LLM把可满足的循环指称系统误判为矛盾，误答不一致比例平均高31个百分点。

[阅读原文](https://arxiv.org/abs/2604.12128)

## 内容

arXiv:2604.12128v3 Announce Type: replace
Abstract: Are language models vulnerable to self-reference itself or to structures in which following references step by step does not settle the truth value? Our findings support the latter. We construct systems of utterances that circularly refer to one another's truth values but admit exactly one consistent truth-value assignment. Following the references step by step (propagation) cannot settle the queried utterance's truth value, whereas searching through all possible cases yields the unique solution. Thus, answering INCONSISTENT, meaning that no consistent assignment exists, is always incorrect. We call this error a phantom paradox: language models mistake satisfiable systems for contradictions and report nonexistent paradoxes. Across four open language models from three families, the rate of INCONSISTENT answers on circular systems is, on average, 31.0 percentage points higher than on grounded twins, which preserve the correct answers but remove only the reference cycles; 36.4 percentage points higher than on constraint twins, which make no mention of truth; and 37.1 percentage points higher than on perplexity-matched controls. In the models' internal representations, the queried utterance's truth value is recovered in grounded twins and perplexity-matched controls but not in circular systems. The truth value is also not recovered in constraint twins, yet INCONSISTENT answers are much rarer there. A post hoc analysis further shows that recovery in grounded twins occurs mainly in graph families in which a single round of propagation settles the queried utterance. Recovery is weak and inconsistent in families requiring multiple rounds, yet the difference in the rate of INCONSISTENT answers is the same in both groups (31.0 percentage points each). Therefore, failure to recover the truth value cannot by itself explain phantom paradoxes.
