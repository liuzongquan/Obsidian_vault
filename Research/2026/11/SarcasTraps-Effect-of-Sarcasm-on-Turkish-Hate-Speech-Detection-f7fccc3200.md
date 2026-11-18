---
title: "SarcasTraps: Effect of Sarcasm on Turkish Hate Speech Detection"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 74
published: "2026-11-18T13:00:00+08:00"
link: "https://arxiv.org/abs/2610.16957"
tags: ["SarcasTraps", "土耳其语", "讽刺仇恨言论"]
---

# SarcasTraps: Effect of Sarcasm on Turkish Hate Speech Detection

构建479条土耳其语讽刺与仇恨言论测试集，微调模型与零样本LLM在讽刺样本上均明显退化。

[阅读原文](https://arxiv.org/abs/2610.16957)

## 内容

arXiv:2610.16957v2 Announce Type: replace-cross
Abstract: Standard hate speech detection datasets often emphasize explicit harmful language, but directed harm can also be expressed indirectly, without clearly hateful wording. Sarcasm is one such form of indirect expression, as it can convey harmful intent through mock praise, exaggeration, humor, or apparent politeness. In this paper, we introduce SarcasTraps, a targeted external test set for analyzing the effect of sarcasm on Turkish hate speech detection. SarcasTraps contains 479 entries annotated along two dimensions: hate speech and sarcasm. We train classifiers using BERTurk and XLM-RoBERTa on two existing Turkish hate speech datasets and evaluate them on SarcasTraps, using it strictly as an external test set. We also evaluate GPT-4.1 and Llama-3.3-70B in a zero-shot setting on SarcasTraps. Results show that sarcasm substantially affects hate speech detection. Fine-tuned encoder models lose recall on sarcastic hate, while zero-shot LLMs maintain higher recall but suffer substantial precision drops on sarcastic examples. These findings show that both fine-tuned hate speech detectors and zero-shot LLMs struggle when sarcasm is involved, and SarcasTraps provides quantitative evidence of this challenge through a targeted Turkish test set. Due to the presence of sensitive and hateful language, SarcasTraps will be shared upon request for academic research purposes. Warning: This paper has examples from the dataset which contains offensive and hateful content towards groups of people.
