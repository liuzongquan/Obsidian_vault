---
title: "Monitoring Activations for Real-Time Detection of Cyber Misuse"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 78
published: "2026-11-30T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.37857"
tags: ["ICP", "激活监控", "网络安全"]
---

# Monitoring Activations for Real-Time Detection of Cyber Misuse

Iris Cyber Probe读取模型激活的小型循环分类器检测网络滥用，检出率93.1%，SGLang下吞吐仅降0.6%。

[阅读原文](https://arxiv.org/abs/2611.37857)

## 内容

arXiv:2611.37857v1 Announce Type: cross
Abstract: A large language model (LLM) that helps a defender secure a system can also assist a user attempting to compromise it. To prevent harmful misuse of LLMs, monitors can be used to recognize when a user starts misusing it and when the LLM starts to provide harmful assistance. However, using a second LLM to check each step of an agentic interaction adds significant inference cost and latency often making this impractical. We introduce Iris Cyber Probe (ICP), a small recurrent classifier that reads the deployed model's activations at every token. We train ICP on top of Beam-501B-A23B using over a million labeled chunks of agentic traces sourced from automated red teaming and vendors where labels identify harmful user requests and model assistance. ICP detects 93.1% of harmful test chunks compared with 72.7% from a Kimi K3 text monitor, when calibrated to flag at most 5% of benign validation traces. For practical real-time use, we integrate ICP into vLLM and SGLang. With SGLang, we measure only a 0.6% reduction in output throughput at 64 concurrent users when the probe runs on one additional GPU.
