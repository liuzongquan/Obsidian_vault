---
title: "LLMApp: Unleashing the Power of Large Language Model for Mobile App Usage Prediction"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 68
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.38772"
tags: ["LLMApp", "App使用预测", "层次预测"]
---

# LLMApp: Unleashing the Power of Large Language Model for Mobile App Usage Prediction

提出LLMApp层次预测框架，用提示压缩与上下文解释预测移动App使用，Top-k指标提升超9%。

[阅读原文](https://arxiv.org/abs/2611.38772)

## 内容

arXiv:2611.38772v1 Announce Type: new
Abstract: Mobile applications serve as gateways to many essential services in human daily life. Mobile app usage prediction can help reduce service delay, support better resource allocation, and assist network operators in managing traffic changes, ultimately improving the quality and responsiveness of mobile services. In this paper, we propose LLMApp, a hierarchical prediction framework that leverages large language models to predict mobile app usage. Specifically, LLMApp employs a prompt compressor to filter redundant long-term usage logs, producing concise summary prompts that the LLM can effectively reason over. A context interpreter encodes diverse contextual information into unified representations and projects them into the LLM's semantic space, enabling joint interpretation of spatiotemporal and behavioral signals. Moreover, a hierarchical predictor leverages LLMs' semantic reasoning capabilities to perform coarse-to-fine mobile app usage prediction. Experiments on two real-world datasets show that LLMApp outperforms baseline approaches over 9% across Top-k Accuracy (ACC@K), Mean Reciprocal Rank (MRR@K), and Normalized Discounted Cumulative Gain (NDCG@K). Further analysis demonstrates that LLMApp exhibits strong robustness and scalability, effectively filters for redundancy, and accurately captures the spatiotemporal patterns underlying user app usage behavior. The code is available at: https://github.com/BoLiupro/LLMApp.
