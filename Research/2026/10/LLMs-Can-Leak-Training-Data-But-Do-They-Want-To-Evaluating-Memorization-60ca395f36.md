---
title: "LLMs Can Leak Training Data But Do They Want To? Evaluating Memorization Propensity in LLMs"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 79
published: "2026-10-28T12:00:00+08:00"
link: "https://arxiv.org/abs/2606.06286"
tags: ["PropMe", "记忆倾向", "训练数据泄漏"]
---

# LLMs Can Leak Training Data But Do They Want To? Evaluating Memorization Propensity in LLMs

提出PropMe区分能力与倾向评估LLM记忆，发现自然句提示复现训练文本远少于前缀攻击。

[阅读原文](https://arxiv.org/abs/2606.06286)

## 内容

arXiv:2606.06286v2 Announce Type: replace-cross
Abstract: Large language models can reproduce training data, but memorization evaluations mostly measure whether models can be made to do so, not whether they do so without adversarial prompting. We introduce PropMe, a framework that pairs a capability evaluation (prefix attacks) with non-adversarial propensity evaluation, and a propensity metric to relate the two. We check every generation against the model's full indexed training corpus with SimpleTrace, an open-source batch implementation of OLMoTrace span matching. We evaluate Comma, its continually pre-trained descendant DFM Decoder, and OLMo3 32B on Common Pile, Dynaword, and Dolma3, with four non-adversarial settings ranging from no prompt to sentences from unseen in-domain sources. Our results show that natural sentence prompts reproduce far less training text than prefix attacks. Generation with no prompt or a single common word, however, reproduces about as much as prefix attacks, or more, in three out of four model-corpus pairs; most of this text is duplicated licenses, code, and templates. In our setting, continual pre-training reduces long verbatim reproduction of the original corpus only modestly. More broadly, we argue that by testing both capability and propensity, we can attain a more comprehensive picture of a model's memorization behavior.
