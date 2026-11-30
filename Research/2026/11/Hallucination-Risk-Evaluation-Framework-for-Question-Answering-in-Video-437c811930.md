---
title: "Hallucination Risk Evaluation Framework for Question-Answering in Video-Language Models"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 76
published: "2026-11-30T13:00:00+08:00"
link: "https://arxiv.org/abs/2609.13288"
tags: ["VideoQA", "幻觉风险评估", "AURC"]
---

# Hallucination Risk Evaluation Framework for Question-Answering in Video-Language Models

提出黑盒目标域评测框架，在不重训模型前提下改进视频问答答案的风险排序，AURC平均降约17-19%。

[阅读原文](https://arxiv.org/abs/2609.13288)

## 内容

arXiv:2609.13288v2 Announce Type: replace
Abstract: Video-language models (VLMs) can assign high confidence to incorrect answers, limiting the deployment of selective video question answering (VideoQA) strategies. This problem can worsen when target videos differ from the development data used to train a reliability estimator. We propose a black-box target-domain evaluation framework that improves the ranking of fixed VLM answers without updating the answering models. We encode cross-model agreement and cross-view variation in a typed response graph and derive two scores: a histogram-based gradient-boosting score trained on development data and a logistic-regression score trained on a labelled target pilot grouped by video. The pilot compares each candidate with the original selected-option probability; a candidate is deployed only when video-level resampling shows a positive, stable improvement; otherwise, the original score is retained. On a held-out 963-question HERBench split, we find that the method reduces mean model-specific area under the risk-coverage curve (AURC) by 16.64%, with a minimum gain of 11.39%. On a separate 911-question Perception Test split, the mean AURC reduction is 18.87%, and the target check retains the original score for InternVL3.5 VLM. Our framework achieves the largest mean reduction in error among seven baselines that do not retrain the answering models. It ranks the risk of existing answers rather than detecting hallucinations, and most of the ranking signal comes from other model families. These results show that target-domain checking can improve VLM answer ranking for selective VideoQA deployment without retraining the answering models.
