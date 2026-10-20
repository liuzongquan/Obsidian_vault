---
title: "Competing Learning in Hybrid Architectures"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 82
published: "2026-10-20T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.26830"
tags: ["混合架构", "竞争学习", "检索能力"]
---

# Competing Learning in Hybrid Architectures

揭示混合架构中循环层与注意力的竞争学习，提出分阶段训练，1B规模下损失与检索任务提升。

[阅读原文](https://arxiv.org/abs/2610.26830)

## 内容

arXiv:2610.26830v1 Announce Type: new
Abstract: Many modern language models have adopted hybrid architectures that incorporate both linear-time recurrence and softmax attention. Modern recurrence layers provide a highly expressive mixing mechanism while ensuring high throughput by compressing contextual information into a fixed-size state, but underperform softmax attention in contextual information retrieval. In this paper, we reveal a Competing Learning phenomenon where different kinds of mixers compete to learn the same function, and when any layer learns a function, it suppresses the corresponding learning signal for other layers. Layer attribution analysis reveals that under typical data distributions, modern recurrence learns retrieval functions faster than softmax attention, causing attention to fail to learn retrieval in most cases. Stopping weight updates in recurrence in the middle of training helps attention learn retrieval. Based on these results, we propose a staged training procedure for pre-training hybrid architectures on natural language. Empirical results on models up to 1B parameters show that our method results in substantial improvement in language modeling loss, common-sense reasoning, as well as a wide range of retrieval-related tasks across different context lengths.
