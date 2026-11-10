---
title: "Catch Your Breath: Adaptive Computation for Self-Paced Sequence Production"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 79
published: "2026-11-10T13:00:00+08:00"
link: "https://arxiv.org/abs/2510.13879"
tags: ["CYB", "自适应计算", "推理扩展"]
---

# Catch Your Breath: Adaptive Computation for Self-Paced Sequence Production

CYB把暂停token当作序贯决策，训练模型自主决定额外计算步数，降低困惑度并提升准确率。

[阅读原文](https://arxiv.org/abs/2510.13879)

## 内容

arXiv:2510.13879v3 Announce Type: replace-cross
Abstract: Within the landscape of inference-time scaling methods for foundation models, a width-based approach to scaling--which involves the insertion of tokens in the input stream to delay model responses--offers a unique advantage by increasing model expressivity while remaining highly parallelizable at both training and inference. The existing literature on training models to utilize tokens relies on the standard cross-entropy objective in which the model output is read out and evaluated only at the final step of a pause sequence. This approach provides no mechanism for the model to regulate its own processing or to signal readiness to respond, treating the additional compute steps as a barrier to skip over rather than a resource to be used adaptively. We propose a supervised loss, Catch Your Breath (CYB), framed as a sequential-decision problem, that trains a model to dynamically and autonomously scale the number of compute steps used for each input token. The model indicates the need for additional compute steps by emitting a special output, delaying its response via a pause. The model can abstain multiple times to obtain longer delays. Our experiments demonstrate that when tokens are included in the input stream, pretraining or fine-tuning with CYB significantly outperforms standard cross-entropy, reducing perplexity and enhancing downstream accuracy with no additional computational or memory cost.
