---
title: "Parvulus: A 10M-Scale World Action Model for Robot Manipulation"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 79
published: "2026-11-30T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.37870"
tags: ["Parvulus", "千万参数", "机器人操作"]
---

# Parvulus: A 10M-Scale World Action Model for Robot Manipulation

Parvulus仅990万参数，通过训练期辅助生成解码器实现物理接地，LIBERO成功率90-92%，延迟低于10毫秒。

[阅读原文](https://arxiv.org/abs/2611.37870)

## 内容

arXiv:2611.37870v1 Announce Type: cross
Abstract: Vision-based robot manipulation increasingly relies on multi-billion parameter models. However, standard imitation learning uses capacity inefficiently. In this work, we show that latent physical grounding improves policy representations. Auxiliary generative decoders ground representations in spatial geometry and dynamics during training. These decoders detach entirely at inference. Trained from scratch on the LIBERO corpus, our 9.9M parameter policy, Parvulus, achieves a 90-92\% success rate. It operates at $>100\,\text{Hz}$ with $<10\,\text{ms}$ latency. By matching models over $100\times$ larger, Parvulus advances the Pareto frontier of parameter efficiency among language-conditioned policies.
