---
title: "TensorCommitments: A Lightweight Verifiable Inference for Large Language Models"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 80
published: "2026-10-26T12:00:00+08:00"
link: "https://arxiv.org/abs/2602.12630"
tags: ["TensorCommitments", "可验证推理", "LLaMA2"]
---

# TensorCommitments: A Lightweight Verifiable Inference for Large Language Models

提出张量原生推理证明方案TC，在LLaMA2上仅增加0.97%证明方开销实现可验证推理。

[阅读原文](https://arxiv.org/abs/2602.12630)

## 内容

arXiv:2602.12630v3 Announce Type: replace-cross
Abstract: Most large language models (LLMs) run on external clouds: users send a prompt, pay for inference, and must trust that the remote GPU executes the LLM without any adversarial tampering. We critically ask how to achieve verifiable LLM inference, where a prover (the service) must convince a verifier (the client) that an inference was run correctly without rerunning the LLM. Existing cryptographic works are too slow at the LLM scale, while non-cryptographic ones require a strong verifier GPU. We propose TensorCommitments (TCs), a tensor-native proof-of-inference scheme. TC binds the LLM inference to a commitment, an irreversible tag that breaks under tampering, organized in our multivariate Terkle Trees. For LLaMA2, TC adds only 0.97% prover and 0.12% verifier time over inference while improving robustness to tailored attacks by up to 48\% over the best prior work requiring a verifier GPU.
