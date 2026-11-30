---
title: "Mind the Domain Gap: Post-Training Robustness Is Geometrically Selective"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 79
published: "2026-11-30T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.36453"
tags: ["GRPO", "灾难性遗忘", "几何分析"]
---

# Mind the Domain Gap: Post-Training Robustness Is Geometrically Selective

提出RETENTION PROBE，发现GRPO与SFT的遗忘差异取决于后续训练数据领域。

[阅读原文](https://arxiv.org/abs/2611.36453)

## 内容

arXiv:2611.36453v1 Announce Type: cross
Abstract: Continually adapting Large Language Models (LLMs) requires acquiring new capabilities without erasing old ones. Recent studies suggest that reinforcement learning (RL) can preserve learned capabilities better than supervised fine-tuning (SFT). However, these comparisons usually evaluate catastrophic forgetting under a fixed downstream training distribution, leaving unclear whether the apparent advantage of RL is intrinsic to the training method or depends on what the model learns next. We introduce RETENTION PROBE, a controlled framework for studying this interaction. We train SFT and GRPO models on the same mathematical reasoning data from the same base model, and then continue training them on data from three domains: mathematics, code, and summarization. We find that the retention difference between GRPO and SFT depends strongly on the domain of subsequent training. When the subsequent data are mathematical, the two methods retain similar fractions of their learned ability (49.68% vs. 49.98%). With code data, the retention is 84.29% for GRPO vs. 78.03% for SFT, while with summarization data it is 95.02% vs. 72.58%, respectively. The difference between GRPO and SFT retention is 22.73 percentage points larger for summarization than for mathematical interference. We further analyze the parameter changes caused by the two training methods. Although the SFT and GRPO updates point in nearly orthogonal directions, the GRPO update is much more concentrated in a small number of directions. These leading directions contain most of the capability gain, but the learned ability also depends strongly on them. This compressible-yet-fragile structure provides a geometric perspective on our main finding: the robustness of a post-trained capability depends not only on how it was learned, but also on the relationship between that capability and the data used for subsequent training.
