---
title: "Whispering Wisely: Smart Subset Selection for ASR Fine-Tuning"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 80
published: "2026-10-27T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.32997"
tags: ["Whisper微调", "k-center选样", "ASR"]
---

# Whispering Wisely: Smart Subset Selection for ASR Fine-Tuning

论文提出基于Whisper编码器嵌入与贪心k-center的子集选择方法，用于ASR微调数据筛选，在希伯来语和丹麦语上小样本预算下优于随机采样。

[阅读原文](https://arxiv.org/abs/2610.32997)

## 内容

arXiv:2610.32997v1 Announce Type: new
Abstract: Automatic Speech Recognition (ASR) models such as OpenAIs Whisper have substantially improved speech recognition quality but remain expensive to fine-tune, especially when large amounts of transcribed audio are available. This makes it challenging for many practitioners to adapt these models to new languages or domains. In this work, we introduce an embedding-based subset selection approach for selecting smaller training sets for ASR fine-tuning. Using Whispers pretrained encoder, we map each audio sample into a fixed-dimensional embedding space and apply a greedy k-center algorithm to select diverse and representative subsets of the training data. We evaluate this approach on both Hebrew and Danish, showing that k-center selection often improves upon random sampling, particularly at smaller subset sizes. An analysis of lexical diversity reveals that k-center subsets capture a broader range of linguistic content than random subsets of the same size, which may help explain their observed effectiveness. Overall, our results demonstrate that embedding-based subset selection provides a practical strategy for ASR subset selection in the two evaluated languages, with the clearest recognition benefits observed at smaller sample budgets.
