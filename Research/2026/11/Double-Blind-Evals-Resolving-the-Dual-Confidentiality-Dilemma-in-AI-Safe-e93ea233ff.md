---
title: "Double Blind Evals: Resolving the Dual Confidentiality Dilemma in AI Safety Auditing"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 82
published: "2026-11-10T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.12604"
tags: ["双盲评测", "安全飞地", "Gemini 2.5"]
---

# Double Blind Evals: Resolving the Dual Confidentiality Dilemma in AI Safety Auditing

首次用H100安全飞地实现模型权重与评测集互不泄露的双盲安全评测试点。

[阅读原文](https://arxiv.org/abs/2611.12604)

## 内容

arXiv:2611.12604v1 Announce Type: cross
Abstract: AI safety evaluations often involve sensitive prompts and proprietary models. Evaluators want to keep their evaluation prompts secret from model owners to prevent purposeful or incidental data leakage, ensuring longer usefulness of their benchmark. Model owners in turn wish to keep their proprietary model weights and inference code within their own secure infrastructure to protect their IP. We present a way forward for "double-blind evals", which provide cryptographic guarantees that an evaluator's prompts are not shared with the model owner, while simultaneously maintaining the confidentiality of the model weights and inference code. To accomplish this, we use secure enclaves that encrypt data in RAM at the hardware level. In a world-first pilot, we test this approach by evaluating a proprietary Google DeepMind model (Gemini 2.5 Flash Lite) against a selection of the private AILuminate benchmark corpus, using an NVIDIA H100 secure enclave on Google Cloud Platform, and using OpenMined's PySyft to maintain data and model privacy. We believe this effort marks the first use of this technology to provide mutual secrecy for one organization's frontier-class proprietary model weights and another organization's closed benchmark.
