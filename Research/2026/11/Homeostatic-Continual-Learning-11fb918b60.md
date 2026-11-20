---
title: "Homeostatic Continual Learning"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 72
published: "2026-11-20T13:00:00+08:00"
link: "https://arxiv.org/abs/2609.13771"
tags: ["持续学习", "稳态机制", "世界模型"]
---

# Homeostatic Continual Learning

提出模仿动物稳态的持续学习方法，通过意图结果离群检测缓解灾难性遗忘。

[阅读原文](https://arxiv.org/abs/2609.13771)

## 内容

arXiv:2609.13771v2 Announce Type: replace
Abstract: I formulate a Continual Learning problem for an autonomous agent that imitates the one animals face. The agent has intents to satisfy. It experiences contexts where different combinations of features are active and impact intent outcomes. I propose a method named ``Homeostatic Continual Learning'' that imitates the one animals use. The agent learns incrementally environment data and features relevant for their intents from the impact of contexts, gradually completes its model and policy and performs well in more and more contexts. The core of the method is to find outliers in the environment data when the agent experiences an outlier in its intent outcome after the context changes. This method enables the agent to learn continuously in changing contexts without catastrophic forgetting. When pursuing many intents concurrently, the agent may build a transformer-like world model with the method where it factorizes the objects in the world into features, abstract objects into comparable instances of concepts and map concepts to intents through features. The world model is composed of semantic nodes and explainable by nature. I discuss the works needed to render the method practical, the connections to many fields in Artificial Intelligence and the broader implications of the method.
