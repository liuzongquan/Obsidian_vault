---
title: "The Curse of Multiple Mediators: Hidden Interaction Effects in Activation Patching"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 76
published: "2026-11-26T13:00:00+08:00"
link: "https://arxiv.org/abs/2606.27510"
tags: ["激活补丁", "中介效应", "可解释性"]
---

# The Curse of Multiple Mediators: Hidden Interaction Effects in Activation Patching

从因果中介分析重新推导激活补丁估计量，指出其中包含交互效应，并在GPT-2 IOI电路上展示由此导致的成分重要性错判。

[阅读原文](https://arxiv.org/abs/2606.27510)

## 内容

arXiv:2606.27510v2 Announce Type: replace-cross
Abstract: Activation patching is a primary tool in mechanistic interpretability. It attributes causal responsibility for a model's behavior to each of its individual components by estimating its natural indirect effect (NIE). Re-deriving the activation patching estimand from causal mediation analysis, we find that the NIE does not solely capture the causal effect through the specific component. It also contains interaction effects (INT) that measure how much the component's causal effect itself depends on the states of other components in the model. A natural response may be to try to eliminate INT by adjusting the estimator or unit of analysis, but each of these potential remedies has predictable failure modes. We demonstrate these failure modes in the GPT-2 IOI circuit; components whose causal importance is conditional on the state of other components are either invisible or artificially inflated. We prove that INT scales with the distance between clean and patched component activations, is negligible when the model is nearly affine between them, and decomposes combinatorially into pairwise and higher-order group interactions. Despite its inevitability, INT is not a nuisance to be eliminated, but rather a diagnostic for interpretability studies. Its individual and group-level magnitude and sign signal when causal conclusions are prompt-dependent, and when greedy NIE-based component ranking will miss mechanisms only discoverable through combinatorial search.
