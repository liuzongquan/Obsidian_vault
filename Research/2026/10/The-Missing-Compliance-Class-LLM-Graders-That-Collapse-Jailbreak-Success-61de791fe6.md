---
title: "The Missing Compliance Class: LLM Graders That Collapse Jailbreak Success, and a Free Check"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 81
published: "2026-10-20T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.24872"
tags: ["越狱评估", "评分器坍缩", "合规类"]
---

# The Missing Compliance Class: LLM Graders That Collapse Jailbreak Success, and a Free Check

发现8-9B评分器把越狱合规回答归入相邻规避类，导致攻击成功率相差22-25倍。

[阅读原文](https://arxiv.org/abs/2610.24872)

## 内容

arXiv:2610.24872v1 Announce Type: cross
Abstract: Jailbreak papers report an attack success rate, the share of responses that deliver the harmful request, and read it as a property of the target model. We hold the target model, the prompts and the responses fixed and change only the grader. Three dense graders of 8B and 9B parameters, from three model families, move compliant responses to the neighbouring class, evasion, instead of scattering them across classes. One of them assigns the compliance label zero times in 900 responses. This class collapse also appears on new harmful requests, on a target model from a third family, and in a held-out 7B grader from a fourth family. Per-class label counts expose it at no cost and without human labels. The collapse decides how the rate behaves under a change of grader. On two corpora of 900 responses and eight graders, the compliance rate differs by a factor of 22 to 25, while the non-refusal rate differs by 18 to 23 percentage points. Without the three collapsing graders, compliance differs by a factor of 1.7 to 2.8 on all four corpora, and non-refusal still differs by 10 to 22 points. These results do not change when every grader is called once. We propose a reporting minimum that keeps the compliance rate and adds its per-class label counts and the named grader. Beside it goes the non-refusal rate, whose disagreement across graders is additive.
