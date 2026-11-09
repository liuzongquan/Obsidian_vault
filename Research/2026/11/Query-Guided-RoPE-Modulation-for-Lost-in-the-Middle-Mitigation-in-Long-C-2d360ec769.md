---
title: "Query-Guided RoPE Modulation for Lost-in-the-Middle Mitigation in Long-Context LLMs"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 79
published: "2026-11-09T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.09554"
tags: ["QGPM", "RoPE调制", "长上下文"]
---

# Query-Guided RoPE Modulation for Lost-in-the-Middle Mitigation in Long-Context LLMs

提出免训练方法QGPM，用查询相关性调制RoPE位置，缓解长上下文中间信息丢失。

[阅读原文](https://arxiv.org/abs/2611.09554)

## 内容

arXiv:2611.09554v1 Announce Type: cross
Abstract: Long-context language models often neglect information in the middle of the input, a phenomenon known as "lost-in-the-middle". Part of this gap may stem from the long-range decay of rotary position embedding (RoPE), which weakens the positional signal between distant tokens. Existing input compression deletes low-importance tokens, and attention reweighting acts only after RoPE has weakened this signal. RoPE-level methods modify positions directly but apply the same remapping to every query. To address these limitations, we propose QGPM (Query-Guided Positional Modulation), a training-free method that reshapes RoPE positions using query relevance from the model's own attention heads. QGPM builds a broad relevance map for lower layers and a sharp one for upper layers. Low-relevance tokens advance by less than one position on fast-rotating planes, pulling relevant evidence toward the query. Slow-rotating planes keep the original layout, with every token in place. Experiments on NoLiMa and RULER with multiple context lengths show that QGPM improves over base models and strong baselines, with the largest gains on retrieval tasks, and generalizes across multiple backbones. Our code is available at https://github.com/iZHpy/QGPM.
