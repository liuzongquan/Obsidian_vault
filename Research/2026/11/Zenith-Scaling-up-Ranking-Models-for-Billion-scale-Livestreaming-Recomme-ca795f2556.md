---
title: "Zenith: Scaling up Ranking Models for Billion-scale Livestreaming Recommendation"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 78
published: "2026-11-24T13:00:00+08:00"
link: "https://arxiv.org/abs/2601.21285"
tags: ["Zenith", "直播推荐", "SMoE"]
---

# Zenith: Scaling up Ranking Models for Billion-scale Livestreaming Recommendation

提出Zenith排序架构，在特征交互与长序列编码中使用SMoE，TikTok Live A/B测试观看时长提升8.11%。

[阅读原文](https://arxiv.org/abs/2601.21285)

## 内容

arXiv:2601.21285v4 Announce Type: replace-cross
Abstract: Accurately capturing feature interactions is essential in recommender systems, and recent trends show that scaling up model capacity could be a key driver for next-level predictive performance. While prior work has explored various model architectures to capture multi-granularity feature interactions, relatively little attention has been paid to efficient feature handling and scaling model capacity without incurring excessive inference latency. In this paper, we address this challenge by presenting Zenith, a scalable and efficient ranking architecture that learns complex feature interactions with minimal runtime overhead. Zenith uses Sparse Mixture-of-Experts (SMoE) as a common capacity-scaling mechanism across feature interaction and long-sequence encoding, while adapting its parameterization to each token regime. The Feature Interaction Unit applies tokenwise attention and SMoE to a small, fixed set of high-dimensional Prime Tokens. In contrast, the Sequence Encoding Unit processes thousands of temporal tokens with SMoE-based query, key, and value projections and an SMoE-based feed-forward network. For the livestreaming-specific delayed-feedback problem, Zenith's Target Modeling Unit efficiently connects timely but incomplete short-horizon supervision with complete long-horizon supervision. Its real-world effectiveness is demonstrated through deployment on TikTok Live, a leading online livestreaming platform that attracts billions of users globally. Our online A/B test achieves gains of 9.93% in Quality Watch Session / User and 8.11% in Quality Watch Duration / User.
