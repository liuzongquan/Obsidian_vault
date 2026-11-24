---
title: "Toward Personalized Sleep Guidance from Wearable Data Using Language Models"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 77
published: "2026-11-24T13:00:00+08:00"
link: "https://arxiv.org/abs/2609.22463"
tags: ["睡眠指导", "可穿戴数据", "小模型蒸馏"]
---

# Toward Personalized Sleep Guidance from Wearable Data Using Language Models

用多智能体流水线构建数据并蒸馏到小模型，实现本地化可部署的个性化睡眠指导。

[阅读原文](https://arxiv.org/abs/2609.22463)

## 内容

arXiv:2609.22463v3 Announce Type: replace-cross
Abstract: Sleep monitoring using wearable data has shown promise for personal health, yet large language model (LLM)-based summarization and question answering remain insufficient for personalized sleep guidance. Training specialized models, however, often requires costly expert annotation. Moreover, privacy and accessibility concerns motivate lightweight, local deployment for end users. We present a two-stage framework to address these challenges. Specifically, in Stage~1, a multi-agent LLM pipeline reasons structured sleep guidance from unannotated wearable records, enabling scalable dataset construction. Stage~2 distills guidance reasoning trajectories into small language models (SLMs) through supervised fine-tuning and integrates a training-free Best-of-$N$ selection strategy to enhance inference. Experimental results demonstrate our method outperforms commercial general and medical LLMs and open-source models. Human evaluation further supports the quality of the generated guidance and the feasibility of personalized sleep guidance with SLMs.
