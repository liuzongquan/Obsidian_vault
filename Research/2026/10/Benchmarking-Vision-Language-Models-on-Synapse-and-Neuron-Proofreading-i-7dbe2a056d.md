---
title: "Benchmarking Vision-Language Models on Synapse and Neuron Proofreading in Connectomics"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 77
published: "2026-10-27T12:00:00+08:00"
link: "https://arxiv.org/abs/2609.36492"
tags: ["连接组学", "VLM校对", "突触识别"]
---

# Benchmarking Vision-Language Models on Synapse and Neuron Proofreading in Connectomics

在连接组学突触与神经元校对任务上基准测试VLM，发现零样本近随机，少量示例与LoRA可接近专家模型。

[阅读原文](https://arxiv.org/abs/2609.36492)

## 内容

arXiv:2609.36492v2 Announce Type: replace-cross
Abstract: We benchmarked vision-language models (VLMs) on the decisions annotators take when inspecting electron microscopy images in connectomics: synapse proofreading (presence and polarity) and neuron proofreading (split errors and merge errors). For synapse proofreading, we evaluated 19 open and 2 closed models across various architectures and sizes under zero-shot, four-shot in-context learning and LoRA settings, against specialist models, on datasets constructed by us using public resources. For neuron proofreading, we evaluated 3 open and 2 closed models on the ConnectomeBench2 dataset, with cross-species transfer from fly and mouse to human and zebrafish. Most models were at chance zero-shot; a few examples helped mainly the closed and largest open ones. LoRA on a few thousand labels brought open models level with specialist models. When evaluated on unseen species, the best adapted VLMs outperformed specialist models in identifying merge errors. The project will be publicly available upon acceptance.
