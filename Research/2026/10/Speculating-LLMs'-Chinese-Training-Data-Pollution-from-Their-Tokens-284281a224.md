---
title: "Speculating LLMs' Chinese Training Data Pollution from Their Tokens"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 79
published: "2026-10-19T12:00:00+08:00"
link: "https://arxiv.org/abs/2508.17771"
tags: ["PoC词元", "训练数据污染", "GPT词表"]
---

# Speculating LLMs' Chinese Training Data Pollution from Their Tokens

定义并检测污染中文词元，发现GPT词表中超40%的长中文词元涉色情或赌博，并据此推测训练数据污染比例。

[阅读原文](https://arxiv.org/abs/2508.17771)

## 内容

arXiv:2508.17771v3 Announce Type: replace
Abstract: Tokens are basic elements in the datasets for LLM training. It is well-known that many tokens representing Chinese phrases in the vocabulary of GPT (4o/4o-mini/o1/o3/4.5/4.1/o4-mini) are indicating contents like pornography or online gambling. Based on this observation, our goal is to locate Polluted Chinese (PoC) tokens in LLMs and study the relationship between PoC tokens' existence and training data. (1) We give a formal definition and taxonomy of PoC tokens based on the GPT's vocabulary. (2) We build a PoC token detector via fine-tuning an LLM to label PoC tokens in vocabularies by considering each token's both semantics and related contents from the search engines. (3) We study the speculation on the training data pollution via PoC tokens' appearances (token ID). Experiments on GPT and other 23 LLMs indicate that tokens widely exist while GPT's vocabulary behaves the worst: more than 40% long Chinese tokens (i.e., a token with more than two Chinese characters) are either porn or online gambling. We validate the accuracy of our speculation method on famous pre-training datasets like C4 and Pile. Then, considering GPT-4o, we speculate that the ratio of "Yui Hatano" related webpages in GPT-4o's training data is around 0.5%.
