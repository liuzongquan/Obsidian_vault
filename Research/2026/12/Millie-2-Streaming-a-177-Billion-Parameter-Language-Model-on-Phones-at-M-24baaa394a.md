---
title: "Millie 2: Streaming a 177-Billion-Parameter Language Model on Phones at Million-Token Context"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 84
published: "2026-12-03T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.41874"
tags: ["Millie 2", "手机端推理", "百万token上下文"]
---

# Millie 2: Streaming a 177-Billion-Parameter Language Model on Phones at Million-Token Context

论文实现177B参数模型在12GB内存手机上以百万token上下文流式推理，iPhone 18 Pro长上下文生成9.9 tokens/s并开源权重。

[阅读原文](https://arxiv.org/abs/2611.41874)

## 内容

arXiv:2611.41874v2 Announce Type: replace
Abstract: Millie 2 runs a 177-billion-parameter language model with a million-token context on a phone with 12 GB of RAM. At that length, its compressed weights and attention data occupy 69.5 GB. On an iPhone 18 Pro, it generates 14.1 tokens/s at short context and 9.9 tokens/s when answering a question about a million-token document. Millie 2 streams model weights by predicting which experts a layer will use and favoring experts whose weights are already in RAM. We propose Residency-Biased Attention (RBA) for streaming attention data. Millie 2 uses an earlier layer's state to score a compact index of the full history, giving a bonus to blocks whose keys and values are already in RAM. The model fetches missing blocks while earlier layers compute. The destination layer then computes attention with the per-token keys and values of its selected blocks. To recover model quality, we keep the compressed weights fixed and train their shared scales under the same expert-selection constraints used on the phone. The resulting model scores close to its parent across reasoning, coding, instruction-following, and agentic benchmarks. We also evaluate browser and Android agents with model inference on the phones. These methods make it practical to run a large language model at long context on a phone even when its compressed weights and attention history together far exceed the phone's RAM. We release the model weights and inference code.
