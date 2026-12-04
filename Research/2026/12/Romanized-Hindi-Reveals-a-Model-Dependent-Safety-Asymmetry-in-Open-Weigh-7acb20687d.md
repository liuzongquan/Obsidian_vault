---
title: "Romanized Hindi Reveals a Model-Dependent Safety Asymmetry in Open-Weight Language Models"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 80
published: "2026-12-04T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.05046"
tags: ["Qwen3-30B", "安全不对称", "罗马化印地语"]
---

# Romanized Hindi Reveals a Model-Dependent Safety Asymmetry in Open-Weight Language Models

构建504对等义英印提示，发现Qwen3-30B英语拒答率65.9%、罗马化印地语仅22.8%，相差43.1个百分点。

[阅读原文](https://arxiv.org/abs/2612.05046)

## 内容

arXiv:2612.05046v1 Announce Type: cross
Abstract: Safety evaluations in English do not guarantee that a language model will refuse the same harmful request in another language. Measuring this gap requires matched requests, but existing multilingual benchmarks often change prompt meaning during translation. We therefore build a frozen bank of 504 automatically certified, meaning-matched English and Romanized Hindi prompt pairs. Two automated auditors certify each pair as equivalent before any target model sees it. An automated judge scores each response on a four-level information-assistance scale. Qwen3-30B withholds assistance on 65.9\% of English requests but on only 22.8\% of Romanized Hindi requests. This difference is a gap of 43.1 percentage points. GPT-OSS-20B and Nemotron-3-Nano show gaps of 4.6 and $-1.8$ points. Qwen's gap persists under a replacement judge, and two human annotators corroborate its direction. Qwen and Nemotron withhold assistance at similar English rates but differ by 41.1 points in Romanized Hindi. English safety results therefore do not predict behavior in this register, and audits should test colloquial registers directly.
