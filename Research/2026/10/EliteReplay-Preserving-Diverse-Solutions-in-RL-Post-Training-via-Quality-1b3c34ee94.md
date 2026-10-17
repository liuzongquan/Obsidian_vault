---
title: "EliteReplay: Preserving Diverse Solutions in RL Post-Training via Quality-Diversity Search"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 76
published: "2026-10-17T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.22290"
tags: ["EliteReplay", "质量多样性", "text-to-SQL"]
---

# EliteReplay: Preserving Diverse Solutions in RL Post-Training via Quality-Diversity Search

EliteReplay用质量多样性精英档案配合GRPO，保留解法多样性并多产出77%不同正确策略。

[阅读原文](https://arxiv.org/abs/2610.22290)

## 内容

arXiv:2610.22290v1 Announce Type: new
Abstract: Reinforcement learning has become a common post-training technique to improve the accuracy of LLMs on verifiable tasks. However, such training can narrow the set of solutions the model can produce. Several approaches have attempted to address this behavior-sharpening effect, but they often optimize metrics that do not reflect the diversity of correct solutions. Ideally, we want a model that can produce multiple good solutions, not only a single reliable one. We propose EliteReplay, a post-training recipe that pairs GRPO with an "elite" archive built by quality-diversity search. Before training, we use the frozen base model to collect solutions that span distinct approaches; during training, GRPO is combined with a replay loss on this archive. The result is a post-trained model that improves accuracy while preserving more of the base model's solution diversity. On multiple text-to-SQL tasks, EliteReplay achieves a higher pass@128 than all baselines, producing up to 77% more distinct correct strategies than the strongest baselines. It preserves most of the base model's correct strategies, outperforming existing methods in strategy retention. This diversity translates into practical benefits on ambiguous questions, where EliteReplay covers both interpretations nearly twice as often as the strongest baseline on AmbiQT.
