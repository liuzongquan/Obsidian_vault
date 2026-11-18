---
title: "On Formal Counterfactual Explanations"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 72
published: "2026-11-18T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.22010"
tags: ["反事实解释", "可解释AI"]
---

# On Formal Counterfactual Explanations

论文形式化最近世界反事实解释为析取范式，并提出可用AXp/CXp机制高效计算合取式解释。

[阅读原文](https://arxiv.org/abs/2611.22010)

## 内容

arXiv:2611.22010v1 Announce Type: new
Abstract: Counterfactual explanations are often seen as counterfactual conditionals under closest-world semantics, requiring one to reason over all minimally distant counterexamples. In contrast, formal XAI typically relies on feature-based abductive explanations (AXps) and contrastive explanations (CXps), which admit efficient computation and a minimal hitting-set duality. This paper bridges these perspectives by (i) characterizing closest-world counterfactual explanations explicitly as a disjunctive normal form over all minimally distant counterexample instances, and (ii) introducing conjunctive counterfactual explanations (CFXps), a subclass of counterfactual antecedents restricted to conjunctions of feature literals that guarantee prediction change. The paper establishes structural results connecting CXps, AXps and CFXps: every CXp induces an AXp for its witness instance, and every CXp together with a witness AXp induces a CFXp whose support is precisely determined by that AXp. These theoretical results yield a modular approach for computing CFXps using existing AXp/CXp machinery. Experiments on a representative set of benchmarks using tree ensembles and neural networks show that CFXp extraction is practically efficient. Compared with popular point-based counterfactual explainers, CFXps generally require no more feature changes and can guarantee the counterfactual prediction beyond a single instance.
