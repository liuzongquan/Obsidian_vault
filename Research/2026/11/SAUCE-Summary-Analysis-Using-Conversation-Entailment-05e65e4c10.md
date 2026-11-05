---
title: "SAUCE: Summary Analysis Using Conversation Entailment"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 78
published: "2026-11-05T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.06812"
tags: ["SAUCE", "对话摘要", "事实蕴含"]
---

# SAUCE: Summary Analysis Using Conversation Entailment

提出无参考、基于事实蕴含的跨语言对话语音摘要评估，可定位幻觉与遗漏并贴合人类判断。

[阅读原文](https://arxiv.org/abs/2611.06812)

## 内容

arXiv:2611.06812v1 Announce Type: new
Abstract: With the growing need for evaluating Large Language Models (LLMs) and their applications to speech, challenges persist in summarizing and evaluating conversations that lack a clear end goal. We introduce SAUCE -- a reference-free, fact-based evaluation pipeline for cross-lingual conversational speech summarization. It measures the accuracy and the fact coverage of a summary through the entailment between conversation and text. We compare SAUCE against several popular summarization metrics and demonstrate the effectiveness of capturing information loss due to transcription and translation error and identifying broken summaries. Crucially, unlike black-box LLM evaluators or dense embedding metrics, SAUCE is inherently explainable: it maps summary scores to discrete, verifiable facts, allowing users to pinpoint exact hallucinations or omissions. We illustrate how this interpretability helps developers systematically profile LLM behaviors and gives end-users an actionable tool to verify summary accuracy in noisy, real-world conditions. Preliminary investigations show SAUCE strongly align with human judgment.
