---
title: "SymAnt: Grounding Long-Horizon Action Anticipation with Adaptable Symbolic Priors"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 82
published: "2026-10-30T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.40632"
tags: ["SymAnt", "神经符号", "动作预测"]
---

# SymAnt: Grounding Long-Horizon Action Anticipation with Adaptable Symbolic Priors

提出SymAnt结合场景图与知识图符号先验，从短观察预测长时动作序列，并支持用户编辑知识。

[阅读原文](https://arxiv.org/abs/2610.40632)

## 内容

arXiv:2610.40632v1 Announce Type: cross
Abstract: As robots and intelligent systems increasingly interact with humans, they must anticipate long sequences of future actions from only brief observations. While purely neural models typically require extensive observations to predict future actions and remain difficult to interpret and adjust, symbolic priors offer a structured alternative. To this end, we introduce SymAnt, a novel neuro-symbolic approach that unifies the expressiveness of neural networks with the structured reasoning of scene and knowledge graphs. Given a short video, SymAnt performs a joint-search over both graphs to construct a symbolic context, enabling unified reasoning over spatial relationships, object attributes, affordances, and associated actions. This symbolic context serves as a prior for an iterative refinement process that progressively generates and improves the sequence of future actions. By grounding predictions in symbolic context, SymAnt anticipates long-horizon actions from short observation windows in a parameter-efficient manner, while enabling users to directly edit the underlying knowledge to adjust predictions without further training. Through our experiments, we demonstrate the effectiveness of SymAnt, particularly when only short observation contexts are available, across five diverse datasets: Breakfast, 50 Salads, EPIC-KITCHENS, EGTEA Gaze+, and Assembly101.
