---
title: "Zero-shot Video Moment Retrieval via Off-the-shelf Multimodal Large Language Models"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 80
published: "2026-11-23T13:00:00+08:00"
link: "https://arxiv.org/abs/2501.07972"
tags: ["Moment-GPT", "零样本检索", "视频片段定位"]
---

# Zero-shot Video Moment Retrieval via Off-the-shelf Multimodal Large Language Models

提出免调优Moment-GPT，用LLaMA-3改写查询、MiniGPT-v2生成候选片段并由VideoChatGPT选择；多个公开数据集优于SOTA。

[阅读原文](https://arxiv.org/abs/2501.07972)

## 内容

arXiv:2501.07972v3 Announce Type: replace-cross
Abstract: The target of video moment retrieval (VMR) is predicting temporal spans within a video that semantically match a given linguistic query. Existing VMR methods based on multimodal large language models (MLLMs) overly rely on expensive high-quality datasets and time-consuming fine-tuning. Although some recent studies introduce a zero-shot setting to avoid fine-tuning, they overlook inherent language bias in the query, leading to erroneous localization. To tackle the aforementioned challenges, this paper proposes Moment-GPT, a tuning-free pipeline for zero-shot VMR utilizing frozen MLLMs. Specifically, we first employ LLaMA-3 to correct and rephrase the query to mitigate language bias. Subsequently, we design a span generator combined with MiniGPT-v2 to produce candidate spans adaptively. Finally, to leverage the video comprehension capabilities of MLLMs, we apply VideoChatGPT and span scorer to select the most appropriate spans. Our proposed method substantially outperforms the state-ofthe-art MLLM-based and zero-shot models on several public datasets, including QVHighlights, ActivityNet-Captions, and Charades-STA.
