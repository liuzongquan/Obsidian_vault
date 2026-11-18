---
title: "Better Rankers, Worse Retrievers: The Hidden Cost of RL Post-Training in Generative Recommendation"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 78
published: "2026-11-18T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.22838"
tags: ["生成式推荐", "RL后训练", "召回下降"]
---

# Better Rankers, Worse Retrievers: The Hidden Cost of RL Post-Training in Generative Recommendation

揭示生成式推荐RL后训练提升top-K命中却降低数百候选召回，归因于负优势惩罚了相似用户的真实下一项，并提出out-of-rollout锚定损失修复。

[阅读原文](https://arxiv.org/abs/2611.22838)

## 内容

arXiv:2611.22838v1 Announce Type: cross
Abstract: Generative recommenders decode the semantic ID of a user's next item with a language model, and post-training them with reinforcement learning (RL) after supervised fine-tuning (SFT) has become standard practice. The gains are mostly reported on the first ten results, yet in deployment such models hand hundreds of candidates to a downstream ranker or reward model. We show that RL post-training has a hidden cost: it improves accuracy at the top of the list (hit@K for small K) but, on all five datasets we study, lowers the recall of the candidate list (hit@K for K in the hundreds). The model becomes a better ranker and a worse retriever. Controlled experiments trace the loss to the negative advantages that RL assigns to the candidates it samples, the rollout. The root cause is that only one next item is logged per user, so RL treats every other candidate as wrong. Yet these candidates are the model's most plausible alternatives, and often the next items of other users with similar histories. Penalising them pushes down exactly what similar users choose next, and these items drop out of those users' candidate lists. This diagnosis points directly to a remedy: out-of-rollout anchoring, a single additional loss term that preserves the SFT model's ordering of the items outside the rollout. It keeps the gain at the top and restores recall to the SFT level on all five datasets, and it is effective under other RL configurations as well. To our knowledge, this is the first systematic study of this recall loss: we measure it, identify its cause, and show that, once the cause is known, a simple remedy suffices.
