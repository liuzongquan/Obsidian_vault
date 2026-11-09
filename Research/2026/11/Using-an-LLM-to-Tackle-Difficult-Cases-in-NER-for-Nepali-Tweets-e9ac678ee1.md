---
title: "Using an LLM to Tackle Difficult Cases in NER for Nepali Tweets"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 78
published: "2026-11-09T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.08967"
tags: ["尼泊尔语NER", "LLM提示", "低资源语言"]
---

# Using an LLM to Tackle Difficult Cases in NER for Nepali Tweets

按PLM token概率划分尼泊尔推文NER难易集，LLM在难例上通过语义相似示例提升F1近10点并超过PLM。

[阅读原文](https://arxiv.org/abs/2611.08967)

## 内容

arXiv:2611.08967v1 Announce Type: new
Abstract: Named entity recognition (NER) is challenging for social media data in a low-resource language. LLMs often lag behind pretrained language models (PLMs) in NER performance, but they show promise in handling cases that PLMs struggle with. Using a dataset of Nepali tweets, we split the test set into "easy" and "hard" cases using token probabilities from a fine-tuned pretrained language model (PLM). We then evaluate an LLM on the hard test cases using 16 different prompt configurations. We find that selecting examples based on semantic similarity and increasing the number of examples improves F1 score by almost 10 points from the baseline configuration. Although the LLM underperforms the PLM on the full and easy test sets, it surpasses the PLM on the hard test set, resulting in an improved score when the two models are combined.
