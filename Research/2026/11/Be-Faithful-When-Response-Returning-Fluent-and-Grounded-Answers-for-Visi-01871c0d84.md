---
title: "Be Faithful When Response: Returning Fluent and Grounded Answers for Vision-Language Models Reinforcement Learning"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 77
published: "2026-11-03T13:00:00+08:00"
link: "https://arxiv.org/abs/2606.29984"
tags: ["FaithfulQA", "VLM强化学习", "视觉忠实"]
---

# Be Faithful When Response: Returning Fluent and Grounded Answers for Vision-Language Models Reinforcement Learning

提出忠实热启动策略，从六个VQA基准构造经评审净化的FaithfulQA数据先做视觉因果对齐，再执行强化学习以稳定训练并提升准确率。

[阅读原文](https://arxiv.org/abs/2606.29984)

## 内容

arXiv:2606.29984v2 Announce Type: replace
Abstract: Reinforcement Learning (RL) is an important paradigm for improving the reasoning capabilities of Vision-Language Models (VLMs). However, directly applying RL to rollout multimodal reasoning can lead to instability, due to the exploitation of language priors, the neglect of visual evidence, and the generation of reasoning traces that are fluent yet not visually grounded. The question arises: Can initially steer the policy toward visually faithful reasoning regime before applying reinforcement learning? To this end, we propose a Faithful Warm-Start (FWS) strategy that first curates samples with explicit vision-language causal relationships from six general VQA benchmarks to construct the FaithfulQA dataset, where each of the image-question pairs gains a certain degree of visual observations, question requirements, commonsense knowledge, domain knowledge, and the final answer. Subsequently, a VLM-based judge is employed to further purify the dataset, ensuring strong causal consistency and visual faithfulness. This warm-start stage equips the model with the capability to understand causally grounded vision-language patterns before subsequent RL optimization under sparse answer-level rewards. Experimental results show that such faithful supervision improves answer accuracy, stabilizes RL training, and reduces visually unsupported reasoning.
