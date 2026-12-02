---
title: "Detecting Prescribed Fire with AlphaEarth Foundations Embeddings"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 65
published: "2026-12-02T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.00313"
tags: ["计划烧除", "AlphaEarth", "遥感嵌入"]
---

# Detecting Prescribed Fire with AlphaEarth Foundations Embeddings

用AlphaEarth嵌入训练随机森林等模型区分计划烧除与其他地表变化，最强模型平衡准确率0.94但站点差异明显。

[阅读原文](https://arxiv.org/abs/2612.00313)

## 内容

arXiv:2612.00313v1 Announce Type: new
Abstract: Although wildfire activity is extensively mapped, prescribed fire is generally less comprehensively documented despite its importance for land management. We use AlphaEarth Foundations (AEF) embeddings, compact learned representations that integrate multiple remote-sensing signals, to distinguish prescribed fire from broader patterns of landscape change. Simple comparisons of AEF embeddings, such as measuring the magnitude of change between time points, can reveal that a landscape has changed but not necessarily what kind of change occurred. We evaluate whether models trained on labeled examples of prescribed fire can isolate fire-related signals from the broader space of landscape change captured by AEF embeddings. Random Forest, TabPFN, Temporal Convolutional Network (TCN), and Transformer models were trained on annual 10 m AEF embeddings from 2017-2024 across seven sites and compared with a cosine-similarity change-magnitude baseline. Supervised models outperformed the baseline at every site, with the strongest models achieving balanced accuracies of up to 0.94, although performance varied across sites and architectures. Feature-importance analysis further showed that the embedding dimensions driving predictions differed across sites, suggesting that the models learned partly site-specific fire signatures rather than a single transferable fire signal. These results demonstrate that labeled examples can help models recover fire-specific signals from AEF representations. With further validation across sites and processes, this framework could support other change-attribution tasks, including disturbance monitoring, recovery mapping, and land-cover conversion.
