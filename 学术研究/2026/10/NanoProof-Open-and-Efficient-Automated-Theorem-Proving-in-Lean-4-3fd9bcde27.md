---
title: "NanoProof: Open and Efficient Automated Theorem Proving in Lean 4"
source: "arXiv Papers(cs.AI)"
category: "学术研究"
score: 82
published: "2026-10-10T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.11605"
tags: ["NanoProof", "Lean 4", "定理证明"]
---

# NanoProof: Open and Efficient Automated Theorem Proving in Lean 4

发布全开源NanoProof定理证明器，MiniF2F-Test pass@16达50.8%，算力比同类低7-90倍。

[阅读原文](https://arxiv.org/abs/2610.11605)

## 内容

arXiv:2610.11605v1 Announce Type: cross
Abstract: We introduce NanoProof, to our knowledge the first factorized execution-guided theorem prover in Lean 4 whose training data, extraction tooling, training pipeline, and weights are all released, making it end-to-end reproducible using open-source resources. To this end, we build and release a dataset of structured proof trees, as well as a tool for programmatic interaction and data extraction within the Lean 4 formal verifier. To support sustainable research, we focus on compute efficiency to facilitate accessible training and evaluation. NanoProof achieves 50.8% pass@16 on MiniF2F-Test, exceeding the two closest systems of its class, HyperTree Proof Search and ABEL, at roughly 90x and 7x less compute, and using more than four orders of magnitude less compute than AlphaProof. Stronger open-weight provers exist, but they are fine-tuned from large pretrained language models and release neither training data nor pipeline; NanoProof shows that the factorized execution-guided class of provers can be rebuilt from scratch with modest resources.
