---
title: "When Should Decision Models Compare Candidates?"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 81
published: "2026-11-17T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.20335"
tags: ["Pointwise", "Setwise", "候选比较"]
---

# When Should Decision Models Compare Candidates?

论文比较逐点、集合与候选注意力三种候选评分，发现Pointwise仍有竞争力，Setwise在部分任务更好。

[阅读原文](https://arxiv.org/abs/2611.20335)

## 内容

arXiv:2611.20335v1 Announce Type: new
Abstract: Language-model agents frequently select among candidate actions, such as tools and web elements. Should decision models score candidates independently or allow their scores to depend on other candidates? We investigate this question by comparing three approaches: Pointwise scoring, Setwise scoring, and Candidate Attention. Across five agent-decision benchmarks, Pointwise scoring remains competitive, while Setwise scoring performs better on some tool-selection and binary-decision tasks. Candidate Attention does not consistently improve upon Pointwise scoring, despite allowing cross-candidate interaction. Using two controlled synthetic tasks, we further examine whether models learn to use candidate-set information. With targeted relational training, Setwise models learn candidate dependencies and generalize to shifted inputs, while Candidate Attention shows weaker transfer. Our results show that access to other candidates does not guarantee effective comparison, and that its benefits depend on both task requirements and training.
