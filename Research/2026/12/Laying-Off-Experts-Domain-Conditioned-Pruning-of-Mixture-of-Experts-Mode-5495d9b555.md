---
title: "Laying Off Experts: Domain-Conditioned Pruning of Mixture-of-Experts Models"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 78
published: "2026-12-02T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.01722"
tags: ["OLMoE", "专家剪枝", "领域路由"]
---

# Laying Off Experts: Domain-Conditioned Pruning of Mixture-of-Experts Models

研究OLMoE专家按领域专门化，按本领域排名剪除25%专家困惑度仅升7%-15%，随机剪枝则升约52%。

[阅读原文](https://arxiv.org/abs/2612.01722)

## 内容

arXiv:2612.01722v1 Announce Type: cross
Abstract: Whether the experts of sparse Mixture-of-Experts (MoE) language models specialize by domain is debated. We study OLMoE-1B-7B with disjoint biomedical, legal and general-text corpora, using two saliency scores, activation rate and REAP. We test layer-wise routing divergence against a resampled noise floor, prune experts by domain at ratios from 2% to 50%, and ablate routing-defined expert groups against matched controls. Biomedical and legal routing diverge from general text and from each other in every layer. Under uniform allocation, removing 25% of the experts by a domain's own ranking raises in-domain perplexity by only 7% to 15% over the unpruned model, whereas random pruning raises it by about 52%. Accuracy holds up less well. It shows no clear loss up to 12.5% to 16% removal in most cases, but at 25% it is 7 to 13 points below the unpruned model, so a small perplexity increase does not guarantee task accuracy. In both ablation designs, removing a domain's own expert group raises its perplexity 2 to 15 times more than removing matched controls. Physical pruning reduces memory nearly in proportion to the experts removed, without changing per-token compute.
