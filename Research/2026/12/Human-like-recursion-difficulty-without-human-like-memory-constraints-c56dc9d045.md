---
title: "Human-like recursion difficulty without human-like memory constraints"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 79
published: "2026-12-02T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.01176"
tags: ["递归难度", "中心嵌套", "Transformer"]
---

# Human-like recursion difficulty without human-like memory constraints

用Transformer复现人类中心嵌套理解困难，发现统计暴露比工作记忆限制更能解释该现象。

[阅读原文](https://arxiv.org/abs/2612.01176)

## 内容

arXiv:2612.01176v1 Announce Type: new
Abstract: This sentence which the unfortunate reader that we are tormenting is struggling to understand exemplifies a central puzzle in human language processing. Most, if not all, languages allow recursion, in the form of nested (center-embedded) clauses like those in the preceding sentence. Yet center-embedding quickly leads to severe processing difficulty. There are two competing explanations of this effect: a memory account (center-embeddings tax working memory resources) and a statistical account (center-embeddings are rare and unexpected). These accounts differ in their predictions about whether a larger working memory capacity would (memory account) or would not (statistical account) unlock deep recursion abilities. This prediction is hard to test in humans because working memory capacity is not very malleable. Here we reasoned that Transformer language models (LMs) offer a useful substitute that simulates human linguistic competence under qualitatively weaker constraints on working memory capacity. We therefore asked whether LMs show human-like recursion difficulty without human-like memory constraints. Across a range of comparative human-LM experiments, we found that the answer is ``yes'': LMs struggled to incrementally complete or parse deeply recursive sentences in ways that qualitatively mirrored human errors. By contrast, even small LMs such as GPT 2 (small) could be directly trained with limited data to show super-human center-embedding abilities. We conclude that human center-embedding difficulty is best explained by statistical exposure, not memory limits.
