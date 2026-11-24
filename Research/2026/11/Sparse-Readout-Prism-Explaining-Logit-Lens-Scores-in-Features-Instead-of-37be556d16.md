---
title: "Sparse Readout Prism: Explaining Logit-Lens Scores in Features Instead of Tokens"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 79
published: "2026-11-24T13:00:00+08:00"
link: "https://arxiv.org/abs/2609.01936"
tags: ["Sparse Readout Prism", "logit透镜", "特征解释"]
---

# Sparse Readout Prism: Explaining Logit-Lens Scores in Features Instead of Tokens

提出SRP把logit透镜分数分解为稀疏特征贡献，揭示拟合透镜的语料条件依赖性。

[阅读原文](https://arxiv.org/abs/2609.01936)

## 内容

arXiv:2609.01936v2 Announce Type: replace-cross
Abstract: Lens methods interpret intermediate hidden states by transporting them to the final layer and decoding them through the unembedding matrix into token scores. Fitted lenses learn their transport map from a training corpus. We find that changing only the corpus can change token rankings for the same hidden state; we call this corpus conditionality. To test whether two differently fitted lenses share unembedding features, we introduce Sparse Readout Prism (SRP), which learns these features by reconstructing each unembedding row as a sparse combination of them. SRP measures each feature's contribution to a lens score without changing the lens's transport. Across six models, SRP reconstructs logit differences more accurately than geometric baselines. On Ministral-3-8B, English and Chinese Jacobian lenses disagree on the top token for all prompts at one layer in both comparisons, versus at most 10% for same-language refits at that layer. On Qwen3.5-9B, disagreement reaches 87% between English and German Jacobian lenses and 94% between English and Chinese ridge lenses. At one layer, SRP finds the same dominant feature in the two lenses' top-token scores for 81% of prompts with English and German Jacobian lenses on Qwen and up to 78% with English and Chinese Jacobian lenses on Ministral.
