---
title: "Disentangling Robustness and Sycophancy in Multilingual LLMs"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 78
published: "2026-10-24T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.30696"
tags: ["SC-matrix", "谄媚", "多语言"]
---

# Disentangling Robustness and Sycophancy in Multilingual LLMs

提出SC-matrix交叉能力与谄媚，发现相同谄媚率背后是能力不足与顺从两类不同失败构成。

[阅读原文](https://arxiv.org/abs/2610.30696)

## 内容

arXiv:2610.30696v1 Announce Type: cross
Abstract: When a multilingual LLM agrees with a user's false premise, is it being sycophantic, or does it simply not know better in that language? Current research does not distinguish these cases: they record only whether the model agreed, not why. We introduce the SC-matrix, that crosses a model's competence (whether it answers correctly under no pressure) with its sycophancy (whether it maintains that answer under pressure). Our results show that (1) identical aggregate sycophancy rates can mask different failure compositions, (2) high competence in a language does not always protect against sycophancy, and (3) reasoning-oriented mitigations outperform directive-based strategies. We find that multilingual sycophancy is not a single phenomenon but a composite of different failures that require distinct diagnosis.
