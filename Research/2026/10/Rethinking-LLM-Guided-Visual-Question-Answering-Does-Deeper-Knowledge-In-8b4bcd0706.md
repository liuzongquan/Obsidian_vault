---
title: "Rethinking LLM-Guided Visual Question Answering: Does Deeper Knowledge Integration Really Help?"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 80
published: "2026-10-14T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.17079"
tags: ["知识VQA", "LLM引导", "融合策略"]
---

# Rethinking LLM-Guided Visual Question Answering: Does Deeper Knowledge Integration Really Help?

系统比较LLM引导在VQA中的融合深度，发现浅层晚期融合优于深层注意力注入。

[阅读原文](https://arxiv.org/abs/2610.17079)

## 内容

arXiv:2610.17079v1 Announce Type: new
Abstract: Knowledge-based Visual Question Answering (VQA) requires reasoning that extends beyond visible image content, demanding external commonsense and factual knowledge. While recent work leverages Large Language Models (LLMs) as knowledge sources, the question of how deeply such guidance should be integrated into a vision language architecture remains underexplored. In this work, we generate structured reasoning guidance, visual focus concepts, distractor elements and external knowledge using Llama~3.3~70B and systematically compare two integration strategies within a unified frozen ViT + FLAN-T5 framework on the OK-VQA benchmark: decision level late fusion and attention-matrix injection. Contrary to the prevailing assumption that deeper integration is superior, we find that shallow late fusion achieves the strongest results (39.4% exact match, +10.0 over the no guidance baseline), outperforming deep attention modification (31.8%) under data scarce fine-tuning. We further contribute an LLM based augmentation pipeline that expands training data more than tenfold via question paraphrasing. Our findings indicate that integration depth must be matched to the data regime.
