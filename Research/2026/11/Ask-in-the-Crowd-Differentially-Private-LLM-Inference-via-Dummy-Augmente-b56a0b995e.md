---
title: "Ask in the Crowd: Differentially Private LLM Inference via Dummy-Augmented Shuffling"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 76
published: "2026-11-20T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.25669"
tags: ["DP-SPD", "差分隐私", "KV缓存"]
---

# Ask in the Crowd: Differentially Private LLM Inference via Dummy-Augmented Shuffling

提出DP-SPD用客户端假查询混洗实现差分隐私推理，复用共享前缀KV缓存提效。

[阅读原文](https://arxiv.org/abs/2611.25669)

## 内容

arXiv:2611.25669v1 Announce Type: new
Abstract: Large language models are increasingly deployed as LLM-as-a-Service (LLMaaS), where user queries are sent to remote LLMs for inference, raising severe privacy concerns about the exposure of sensitive user inputs. Differentially private inference mitigates these risks by injecting noise into input embeddings. However, existing methods struggle to balance privacy and utility, as stronger privacy protection often leads to substantial accuracy degradation in LLM inference.
In this work, we propose DP-SPD, a differentially private LLM inference framework that protects user queries by hiding the real query among client-generated dummy queries. All queries are randomly shuffled before being sent to the server, preventing direct identification of the user's true intent. To improve inference efficiency, we exploit the shared-prefix structure among queries and reuse transformer key--value (KV) caches during decoding. We analyze the privacy guarantee of DP-SPD and evaluate its utility on classification and generation tasks, as well as its privacy protection under QIA, EIA, and GPT-based attacks. Experimental results show that our method achieves strong inference-time privacy protection and near-plaintext utility while improving inference efficiency through shared-prefix KV-cache reuse.
