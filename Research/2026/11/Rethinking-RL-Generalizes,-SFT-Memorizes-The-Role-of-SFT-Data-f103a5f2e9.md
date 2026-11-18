---
title: "Rethinking \"RL Generalizes, SFT Memorizes\": The Role of SFT Data"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 81
published: "2026-11-18T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.14912"
tags: ["SFT数据", "RL泛化", "Qwen2.5"]
---

# Rethinking "RL Generalizes, SFT Memorizes": The Role of SFT Data

实验显示匹配正确rollout数量与总预算后SFT可媲美甚至优于RL，尾部解法提供泛化信号。

[阅读原文](https://arxiv.org/abs/2611.14912)

## 内容

arXiv:2611.14912v2 Announce Type: replace-cross
Abstract: Large language models trained with Reinforcement Learning (RL) with verifiable rewards exhibit strong reasoning ability and broad generalization, whereas models trained with Supervised Fine-Tuning (SFT) are often viewed as more prone to memorization and limited transfer. This paper rethinks this distinction through the lens of SFT training data on widely used Qwen2.5 and Qwen3 series models. First, we study the role of data source and show that it is critical: a carefully mixed SFT dataset substantially outperforms data generated solely by a larger model. Second, we study the role of data scale and show that matching the number of correct rollouts between SFT and RL greatly improves SFT generalization, while matching the total rollout budget enables SFT to generalize as well as RL. Combining these two factors further enables SFT to generalize even better than RL. Third, by using LLM annotations to characterize the solution methods in training rollouts, we show that larger datasets cover more tail methods and that these tail methods provide generalizable reasoning signals. Finally, we support these empirical findings theoretically by analyzing the training dynamics of shallow transformers under both RL and SFT.
