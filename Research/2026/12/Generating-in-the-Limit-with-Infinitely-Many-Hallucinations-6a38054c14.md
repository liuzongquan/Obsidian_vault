---
title: "Generating in the Limit with Infinitely Many Hallucinations"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 72
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2606.28354"
tags: ["生成极限", "精度-召回", "理论分析"]
---

# Generating in the Limit with Infinitely Many Hallucinations

在精度-召回框架下重析语言生成极限，允许频率趋零的无限错误仍保持精度为一，可严格提升召回。

[阅读原文](https://arxiv.org/abs/2606.28354)

## 内容

arXiv:2606.28354v2 Announce Type: replace
Abstract: The classic paradigm of language identification in the limit models learning as a game between an adversary, who reveals strings from an unknown target language, and a learner tasked with identifying that language. The recently introduced framework of language generation in the limit shifted the objective to better reflect modern language modeling, requiring the learner to produce valid, unseen strings from the target language. Related work highlighted a fundamental tension: a broad coverage of the target often comes at the cost of validity. We introduce a new notion of precision and recast this problem within a precision--recall framework. We analyze generation in the limit under varying constraints on enumeration, novelty, and validity, aimed at reflecting settings closer to those encountered by large language models. A key contribution is our analysis of learners that are not eventually valid: we allow infinitely many mistakes, provided their frequency tends to zero so that precision remains one. We show that this relaxation can strictly increase recall when the adversary permanently withholds a large portion of the target language. We also study a continuous relaxation of the novelty constraint that requires only a fixed fraction of outputs to be novel. Taken together, our results move toward a more realistic model of language generation where occasional errors and repetitions are unavoidable, but their rates are controlled.
