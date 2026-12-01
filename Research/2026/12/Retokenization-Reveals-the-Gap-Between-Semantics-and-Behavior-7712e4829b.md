---
title: "Retokenization Reveals the Gap Between Semantics and Behavior"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 83
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.39274"
tags: ["重分词", "一致性训练", "对抗分词"]
---

# Retokenization Reveals the Gap Between Semantics and Behavior

研究非规范分词下模型行为脆弱性，提出一致性训练使不同重分词提示输出一致，提升对抗分词鲁棒性但略损基准准确率。

[阅读原文](https://arxiv.org/abs/2611.39274)

## 内容

arXiv:2611.39274v1 Announce Type: cross
Abstract: Language models are trained under a deterministic canonical tokenization, yet every byte string admits exponentially many non-canonical token sequences that decode to it. Although such sequences never occur during training, models exhibit partial invariance to them, and in some settings, such as character-level word games, non-canonical inputs even improve accuracy. This invariance is nevertheless fragile: byte-identical prompts can induce divergent behavior, and adversarial tokenizations were found to circumvent safety alignment. We give a mechanistic account of this fragility and introduce a family of consistency-training objectives that enforce agreement across retokenizations of the prompt while keeping the output space canonically tokenized. We prove that retokenizing only the prompt leaves the training optimum unchanged, whereas retokenizing the target raises the irreducible entropy of the target distribution. Across three model families, consistency-tuned models are more robust to adversarial tokenization, at some loss of benchmark accuracy, while transfer to other attacks depends on the objective. Probing shows that the attack suppresses the linearly decodable refusal signal in the residual stream, and that after consistency training the signal persists under attack in its original subspace.
