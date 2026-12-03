---
title: "From Interests to Semantic IDs: Retrieval-Grounded Credit Assignment for Generative Recommendation"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 77
published: "2026-12-03T13:00:00+08:00"
link: "https://arxiv.org/abs/2609.29983"
tags: ["语义ID", "信用分配", "生成式推荐"]
---

# From Interests to Semantic IDs: Retrieval-Grounded Credit Assignment for Generative Recommendation

以检索方式对推理轨迹中的兴趣假设做查询归因，实现span级信用分配，缓解语义ID推荐奖励稀疏。

[阅读原文](https://arxiv.org/abs/2609.29983)

## 内容

arXiv:2609.29983v2 Announce Type: replace-cross
Abstract: Semantic IDs (SIDs) encode each catalog item as a short token sequence, enabling generative recommenders to predict the next item autoregressively. Reasoning-enhanced variants, an increasingly common extension, first generate a textual trace and then decode a next-item SID by beam search. Such recommenders are commonly trained with group-relative policy optimization under an exact-match SID reward, which is sparse in large catalogs. Two failure modes follow. When all rollouts in a group miss the target, the group yields zero advantage and no learning signal. Rollouts sharing the same SID reward receive identical advantages, however much their traces differ. In both cases the reward reflects only the decoded SID, never the reasoning that produced it. This creates a credit-assignment gap.
We address this gap with retrieval-grounded query attribution. Each trace is structured into a history summary, a set of interest hypotheses, and a final SID. A frozen retriever executes every hypothesis as a catalog query, so that each hypothesis becomes independently verifiable rather than judged only through the final SID. A rollout is rewarded when any of its queries retrieves the target within the top-K, and per-query hit indicators localize that reward to individual hypotheses. Credit is thus assigned at the span level: only hypotheses that individually hit receive positive retrieval advantage, while the retrieval channel never updates the final SID span. Rollouts that share a SID reward can therefore receive different updates. Across experiments on three Amazon Reviews datasets, this yields consistent improvements in SID recommendation. On Video Games, an oracle analysis further reveals the potential of interest-conditioned SID decoding: selecting the target-relevant query among generated interests improves both recall and ranking.
