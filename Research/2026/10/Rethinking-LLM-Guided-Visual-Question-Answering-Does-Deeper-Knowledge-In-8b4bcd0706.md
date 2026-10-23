---
title: "Rethinking LLM-Guided Visual Question Answering: Does Deeper Knowledge Integration Really Help?"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 76
published: "2026-10-23T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.17079"
tags: ["OK-VQA", "LLM引导", "融合深度"]
---

# Rethinking LLM-Guided Visual Question Answering: Does Deeper Knowledge Integration Really Help?

用Llama 3.3生成视觉概念与外部事实引导VQA，发现决策级晚期融合优于注意力注入，精确匹配提升10点。

[阅读原文](https://arxiv.org/abs/2610.17079)

## 内容

arXiv:2610.17079v2 Announce Type: replace
Abstract: Some questions about an image need commonsense or factual knowledge that its pixels do not contain. Large Language Models (LLMs) can supply this knowledge to Visual Question Answering (VQA) systems, but the depth at which their guidance should enter a vision-language model remains unclear. We prompt the 70-billion-parameter Llama~3.3 model to describe, for each question, the visual concepts to focus on, the distractors to ignore and the external facts needed. We inject this guidance into a frozen Vision Transformer (ViT) paired with an instruction-tuned Text-to-Text Transfer Transformer (T5) in two ways: decision-level late fusion and attention-matrix injection. On the Outside Knowledge VQA (OK-VQA) benchmark, and contrary to the common view that deeper is better, the shallow route wins: late fusion reaches 39.4% exact match, +10.0 points above an unguided baseline, while attention injection reaches only 31.8% under data-scarce fine-tuning. An LLM paraphrasing pipeline also enlarges the training set more than tenfold. The results suggest that integration depth should be matched to the data regime.
