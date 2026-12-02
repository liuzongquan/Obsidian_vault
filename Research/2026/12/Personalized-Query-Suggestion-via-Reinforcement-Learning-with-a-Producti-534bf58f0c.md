---
title: "Personalized Query Suggestion via Reinforcement Learning with a Production Search Engine in the Loop"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 82
published: "2026-12-02T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.02013"
tags: ["查询推荐", "强化学习", "生产搜索引擎"]
---

# Personalized Query Suggestion via Reinforcement Learning with a Production Search Engine in the Loop

以生产搜索引擎为环境用强化学习训练小LLM生成个性化查询建议，Hit@10提升9.5%。

[阅读原文](https://arxiv.org/abs/2612.02013)

## 内容

arXiv:2612.02013v1 Announce Type: cross
Abstract: Personalized query suggestion guides users toward what to search for by recommending queries tailored to their interests. Most prior work optimizes how appealing a suggested query is, but in production the query should also return search results the user finds valuable. On a large-scale gaming platform with a continually growing catalog, we train a small LLM to generate query suggestions from a user's recent play history via reinforcement learning, with the production search engine as the environment. Each query is rewarded by how well its search results cover the user's future game interests, and the query set is further rewarded for covering them jointly. On unseen users and later time periods, the trained model improves Hit@10 and Recall@10 by 9.5% and 11.3% over the initial model, and training with both rewards improves set-level recall@10 by 9.5%. This shows that a production search engine can serve directly as a training environment for personalized query suggestion, steering suggestions toward better search results.
