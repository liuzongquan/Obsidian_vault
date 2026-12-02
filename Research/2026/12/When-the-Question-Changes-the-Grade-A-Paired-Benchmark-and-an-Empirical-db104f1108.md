---
title: "When the Question Changes the Grade: A Paired Benchmark and an Empirical Audit of Mathematical Answer Verifiers"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 70
published: "2026-12-02T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.00605"
tags: ["数学答案判定", "配对基准", "阈值校准"]
---

# When the Question Changes the Grade: A Paired Benchmark and an Empirical Audit of Mathematical Answer Verifiers

用84对条件变化题目审计数学答案判定器，发现模型排序正确但阈值设定导致大量误判。

[阅读原文](https://arxiv.org/abs/2612.00605)

## 内容

arXiv:2612.00605v1 Announce Type: new
Abstract: A mathematical answer can satisfy one version of a problem and fail another even when the reference and candidate answers stay fixed. We use this property to evaluate four learned judges on 84 condition-changing pairs across seven task families. We also vary the candidate while holding the problem fixed. Qwen3-4B gave the valid candidate a higher Yes-minus-No score in 77 of 84 pairs, yet at its default threshold it graded both sides correctly in only 30. A threshold chosen on the other six families raised this to 34. In a separate audit of 853 archived responses, an algebraic parser accepted two hexadecimal numerals that differ by 48. Comparing numerals in the requested base corrected five decisions on the discovery split. On 291 responses to unseen questions, both pipelines agreed with 246 publisher labels. These results distinguish three abilities that an aggregate accuracy score can obscure: detecting a change in requirements, acting on it at a decision threshold, and interpreting the mathematical object being graded.
