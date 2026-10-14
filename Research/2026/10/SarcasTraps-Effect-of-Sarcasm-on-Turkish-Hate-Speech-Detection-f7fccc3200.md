---
title: "SarcasTraps: Effect of Sarcasm on Turkish Hate Speech Detection"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 73
published: "2026-10-14T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.16957"
tags: ["SarcasTraps", "讽刺检测", "土耳其语仇恨言论"]
---

# SarcasTraps: Effect of Sarcasm on Turkish Hate Speech Detection

构建土耳其语讽刺仇恨言论测试集SarcasTraps，发现微调编码器与零样本LLM均受讽刺影响。

[阅读原文](https://arxiv.org/abs/2610.16957)

## 内容

arXiv:2610.16957v1 Announce Type: cross
Abstract: Standard hate speech detection datasets often emphasize explicit harmful language, but directed harm can also be expressed indirectly, without clearly hateful wording. Sarcasm is one such form of indirect expression, as it can convey harmful intent through mock praise, exaggeration, humor, or apparent politeness. In this paper, we introduce SarcasTraps, a targeted external test set for analyzing the effect of sarcasm on Turkish hate speech detection. SarcasTraps contains 479 entries annotated along two dimensions: hate speech and sarcasm. We train classifiers using BERTurk and XLM-RoBERTa on two existing Turkish hate speech datasets and evaluate them on SarcasTraps, using it strictly as an external test set. We also evaluate GPT-4.1 and Llama-3.3-70B in a zero-shot setting on SarcasTraps. Results show that sarcasm substantially affects hate speech detection. Fine-tuned encoder models lose recall on sarcastic hate, while zero-shot LLMs maintain higher recall but suffer substantial precision drops on sarcastic examples. These findings show that both fine-tuned hate speech detectors and zero-shot LLMs struggle when sarcasm is involved, and SarcasTraps provides quantitative evidence of this challenge through a targeted Turkish test set. Due to the presence of sensitive and hateful language, SarcasTraps will be shared upon request for academic research purposes. Warning: This paper has examples from the dataset which contains offensive and hateful content towards groups of people.
