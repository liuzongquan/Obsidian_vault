---
title: "Cognitive Map in Large Language Models"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 84
published: "2026-10-21T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.25596"
tags: ["认知地图", "关系推理", "虚假记忆"]
---

# Cognitive Map in Large Language Models

通过关系推理和因果mosaic实验，发现十亿参数以上LLM形成类认知地图的抽象关系表示并可植入虚假记忆。

[阅读原文](https://arxiv.org/abs/2610.25596)

## 内容

arXiv:2610.25596v1 Announce Type: new
Abstract: It has long been proposed that animals construct cognitive maps to support flexible behavior in novel environments. We tested whether large language models form similar representations using relational reasoning tasks and causal "mosaic experiments" that manipulate internal activations in open-weight language models. Models beyond the ten-billion-parameter scale successfully inferred unstated relationships between entities and generalized to synthetic entity names. Across model and task families, models generated abstract representations of relational structure and combined them additively with representations of entity identity, binding entities to roles within that structure. Models stored observed relationships as pairwise links that they composed retrospectively when queried, rather than prospectively positioning each entity in a global coordinate system. Binding was mediated by a sparse, distributed set of key--value pairs; by perturbing these pairs, we implanted "false memories" that altered model behavior in predictable ways. Overall, our findings reveal an internal organization analogous to a cognitive map that explains how language models reason with limited information.
