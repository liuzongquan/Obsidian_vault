---
title: "An Axiomatic Analysis of DPO and NLHF as Reference-Dependent Probabilistic Voting Rules"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 81
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.39371"
tags: ["DPO", "NLHF", "社会选择"]
---

# An Axiomatic Analysis of DPO and NLHF as Reference-Dependent Probabilistic Voting Rules

将DPO与NLHF视为依赖参考的概率投票规则，分析单调性、变人口与交换性等公理，并在CoVal数据上实证违规频率。

[阅读原文](https://arxiv.org/abs/2611.39371)

## 内容

arXiv:2611.39371v1 Announce Type: cross
Abstract: Post-training methods for large language models (LLMs) implicitly aggregate diverse human feedback in ways that can be studied explicitly using social choice theory. In this paper, we adopt the perspective that for each post-training method, there is a corresponding reference-dependent probabilistic voting rule. Taking Direct Preference Optimization (DPO) and Nash Learning from Human Feedback (NLHF) as our case studies, we study axiomatic properties of the associated voting rules. First, we show that NLHF violates one of the central axioms of social choice, namely monotonicity, if and only if its KL regularization parameter is below a bound, whereas DPO satisfies monotonicity regardless of its regularization parameter. Second, we show that while DPO is often associated with Borda-style aggregation, when DPO is regarded as a reference-dependent probabilistic voting rule, it violates two variable population axioms that the standard probabilistic version of Borda satisfies. Third, we show that unlike DPO, NLHF violates a commutativity axiom from Bayesian epistemology, which has practical implications for staged post-training. Finally, we conduct an empirical study of the frequency and magnitude of axiom violations in the CoVal dataset using real base models.
