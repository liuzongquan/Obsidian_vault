---
title: "PhantomBench: Benchmarking the Non-existential Threat of Language Models"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 82
published: "2026-12-04T13:00:00+08:00"
link: "https://arxiv.org/abs/2606.11105"
tags: ["PhantomBench", "幻觉基准", "非存在概念"]
---

# PhantomBench: Benchmarking the Non-existential Threat of Language Models

论文提出含 6 万余个非存在术语的 PhantomBench，测试 23 个模型，部分场景幻觉率高达 86.7%。

[阅读原文](https://arxiv.org/abs/2606.11105)

## 内容

arXiv:2606.11105v3 Announce Type: replace
Abstract: Hallucinations, where language models (LMs) generate factually ungrounded responses, pose serious risks, as users tend to blindly rely on them. This is particularly concerning in high-stakes domains, where consequences of such model behavior can lead to significant harms. Despite notable progress in understanding hallucinations, it remains unclear how reliably these models can recognize the limits of their knowledge. We introduce PhantomBench, the first large-scale benchmark of its kind, comprising more than 60K non-existent terms and entities derived from real concepts across diverse domains. Using our benchmark, we evaluate a total of 23 models of various types and sizes. We show staggering hallucination rates across the board (with average rates as high as 86.7% in some cases), and note that even frontier models surprisingly fail to abstain on non-existent concepts, especially when the input presumes their existence. We then show that PhantomBench can serve as a proxy for studying model behavior on rare concepts for which models are more prone to hallucinate. We also provide a pipeline to construct PhantomBench, enabling scalable generation of non-existent concepts tailored to the specific needs of researchers and practitioners.
