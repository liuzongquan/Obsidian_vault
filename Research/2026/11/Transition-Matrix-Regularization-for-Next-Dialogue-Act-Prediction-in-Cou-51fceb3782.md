---
title: "Transition-Matrix Regularization for Next Dialogue Act Prediction in Counselling Conversations"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 74
published: "2026-11-03T13:00:00+08:00"
link: "https://arxiv.org/abs/2604.18539"
tags: ["对话行为预测", "KL正则", "咨询对话"]
---

# Transition-Matrix Regularization for Next Dialogue Act Prediction in Counselling Conversations

用KL正则把预测对话行为分布对齐语料转移统计，德语咨询对话macro-F1相对提升9%-42%。

[阅读原文](https://arxiv.org/abs/2604.18539)

## 内容

arXiv:2604.18539v2 Announce Type: replace-cross
Abstract: This paper studies how empirical dialogue-flow statistics can be incorporated into Next Dialogue Act Prediction (NDAP). A KL regularization term is proposed that aligns predicted act distributions with corpus-derived transition patterns. Evaluated on a 60-class German counselling taxonomy using 5-fold cross-validation, this improves macro-F1 by 9--42% relative depending on encoder and substantially improves dialogue-flow alignment. Cross-dataset validation on HOPE suggests that improvements transfer across languages and counselling domains. In systematic ablations across pretrained encoders and architectures, the findings indicate that transition regularization provides consistent gains and disproportionately benefits weaker baseline models. The results suggest that lightweight discourse-flow priors complement pretrained encoders, especially in fine-grained, data-sparse dialogue tasks.
