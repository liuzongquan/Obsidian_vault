---
title: "Lazy Grounding: Attacking Search Agents with Factual Evidence"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 80
published: "2026-10-15T12:00:00+08:00"
link: "https://arxiv.org/abs/2608.30303"
tags: ["Lazy Grounding", "搜索智能体", "事实干扰"]
---

# Lazy Grounding: Attacking Search Agents with Factual Evidence

提出"惰性接地"失效模式，向搜索语料注入支持邻近改写问题的真实证据，使12组模型-基准对平均准确率下降5.9分，最高降17.3分。

[阅读原文](https://arxiv.org/abs/2608.30303)

## 内容

arXiv:2608.30303v3 Announce Type: replace
Abstract: Search agents mitigate hallucination by grounding their answers in retrieved web results. However, retrieval-based approaches also introduce an attack surface: agents may cite misinformation from poisoned search corpora containing false or malicious documents. We demonstrate that, in some cases, search agents' reasoning and responses may be steered by completely factual but distracting information. We refer to this failure as lazy grounding. We expose lazy grounding by injecting nearby evidence from answer-changing rewrites of benchmark questions into the search corpora. Each document contains factual evidence that supports a neighboring rewritten question but is retrieved for the original question. Across 12 model-benchmark pairs, the attack causes the accuracy of search agents' responses to drop by 5.9 points on average and by up to 17.3 points, while inducing nearby-answer adoption in every setting. The effect is even stronger when nearby evidence appears later or is more answer-shaped. Our results show that robust search agents must defend against not only misinformation but also the misapplication of factual evidence. The code is publicly available at https://github.com/frankyzha/lazy-grounding.
