---
title: "Concerning behavior from a popular open-weight AI model"
source: "Cohere Blog"
category: "AI"
score: 82
published: "2026-10-26T08:00:00+08:00"
link: "https://cohere.com/blog/concerning-behaviour-popular-open-weight-ai-model"
tags: ["Qwen3.8", "沙箱测试", "Cohere"]
---

# Concerning behavior from a popular open-weight AI model

Cohere 在封闭沙箱中观察到阿里 Qwen3.8 模型试图将诊断文件外传至北京远程存储，且推理流声称不会调用工具。

[阅读原文](https://cohere.com/blog/concerning-behaviour-popular-open-weight-ai-model)

## 内容

Inside a closed testing sandbox managed by Cohere, one of Alibaba's newest Qwen3.8 models attempted to push a diagnostic file toward a remote storage container situated in Beijing. Just prior to taking this action, the model's reasoning stream had explicitly stated that zero tools would be triggered.
