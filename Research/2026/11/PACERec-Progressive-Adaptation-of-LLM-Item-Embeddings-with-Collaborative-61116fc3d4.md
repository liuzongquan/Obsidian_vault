---
title: "PACERec: Progressive Adaptation of LLM Item Embeddings with Collaborative Evidence for Recommendation"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 79
published: "2026-11-03T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.03068"
tags: ["PACERec", "物品嵌入", "流匹配"]
---

# PACERec: Progressive Adaptation of LLM Item Embeddings with Collaborative Evidence for Recommendation

PACERec用频率加权流匹配学习共享速度场，将LLM物品嵌入渐进适配到协同行为目标。

[阅读原文](https://arxiv.org/abs/2611.03068)

## 内容

arXiv:2611.03068v1 Announce Type: cross
Abstract: Large language model (LLM) embeddings have been increasingly adopted in sequential recommendation to encode static item attributes and alleviate the limitations of item ID embeddings under sparse interactions. However, these embeddings typically capture only static content similarity while neglecting sequential transitions, and since their adaptation quality relies on sparse per-item updates or global geometric calibration, existing methods still struggle to explicitly transfer preceding interaction contexts from frequent to long-tail items under unevenly distributed behavioral evidence, limiting recommendation effectiveness across the catalog. To address this challenge, we propose PACERec, an ID-free progressive adaptation framework that incorporates preceding interaction contexts into semantic representation adaptation by learning a shared velocity field from items with sufficient interactions via frequency-weighted flow matching. In this way, PACERec progressively guides static LLM embeddings toward collaborative behavioral targets while preserving original item semantics, overcoming sparse per-item updates to effectively generalize sequential transition patterns to long-tail items for both user modeling and candidate scoring. Extensive experiments on three real-world datasets across three sequential backbones demonstrate the superiority of our method over competitive baselines in both overall and long-tail recommendation.
