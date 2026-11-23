---
title: "How Long Will My Language Model Run? A Benchmark for Pre-Execution Runtime Prediction"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 80
published: "2026-11-23T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.26875"
tags: ["PreRun", "运行时预测", "GPU集群"]
---

# How Long Will My Language Model Run? A Benchmark for Pre-Execution Runtime Prediction

发布PreRun基准，用801条训练与1884条推理记录评测LLM预测运行时长。

[阅读原文](https://arxiv.org/abs/2611.26875)

## 内容

arXiv:2611.26875v1 Announce Type: new
Abstract: Researchers submitting deep learning jobs to shared GPU clusters need runtime estimates to request time limits, choose hardware, and budget compute. Large language models (LLMs) offer a tempting shortcut: describe the job and ask. We introduce PreRun, a benchmark for predicting deep learning training and inference runtime from information available before execution. PreRun contains 801 training and 1,884 inference records of language and vision models collected on a GPU cluster, paired with workload configurations and explicitly defined timing targets. It also includes 64 text-generation configurations measured under standardized conditions, each in three separate program launches. We compare three LLMs (Qwen3.5-9B, GPT-OSS-120B, and Claude Opus 5.5) with regression baselines and evaluate analytical estimates on a supported forward-pass subset. On 16 held-out generation configurations, the open-weight LLMs underestimate latency by 90-99% on average without examples. Claude's zero-shot mean absolute error is 4.5 times that of a Random Forest fit on 32 configurations. Five labeled examples substantially reduce Claude's generation error, but their benefit varies across timing targets. We will open-source our data and evaluation pipeline upon acceptance.
