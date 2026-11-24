---
title: "BehaviorICL: Task-Conditioned Decoder States for Visual In-Context Learning"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 80
published: "2026-11-24T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.28081"
tags: ["BehaviorICL", "视觉上下文学习", "解码器状态"]
---

# BehaviorICL: Task-Conditioned Decoder States for Visual In-Context Learning

用目标VLM解码器状态选择任务条件化演示，免训练版本在八数据集平均准确率领先。

[阅读原文](https://arxiv.org/abs/2611.28081)

## 内容

arXiv:2611.28081v1 Announce Type: new
Abstract: The usefulness of an in-context demonstration for a vision-language model (VLM) depends on both the query image and the task posed about it. We study whether the frozen target VLM's own decoder states, read before answer generation, can select such demonstrations. BehaviorICL represents each image and task by a task-conditioned processing signature, the hidden states at the final input position across all decoder layers. Its training-free variant, BehaviorICL-Raw, averages cosine similarities between corresponding layer states and passes the retrieved examples with their reference answers to the same VLM. When the same NICO++ images are asked about their object or their context, Raw retrieves largely different demonstrations for the two questions and outperforms an image retriever given task-matched demonstrations on both VLMs. Across two VLMs and eight classification and visual question answering datasets, Raw gives the highest average accuracy among training-free retrievers on both VLMs and exceeds RICES with a CLIP ViT-L/14 encoder by 3.83 points on Qwen and 1.85 on InternVL. A lightweight shared projection, BehaviorICL-Proj, brings further gains on classification. Analyses of extraction text, decoder depth and bank answers help explain these gains, and attention analysis describes how the task text shifts attention at the extraction position toward the classified object. These results support the target VLM's internal states as a practical basis for visual in-context learning.
