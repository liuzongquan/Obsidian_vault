---
title: "From Hidden States to Confessions: Auditing Deception in Reasoning Models"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 83
published: "2026-11-10T13:00:00+08:00"
link: "https://arxiv.org/abs/2606.17478"
tags: ["StateWitness", "欺骗检测", "隐藏状态审计"]
---

# From Hidden States to Confessions: Auditing Deception in Reasoning Models

提出隐藏状态审计解码器StateWitness，七个欺骗数据集平均AUROC 0.916并有证据追踪。

[阅读原文](https://arxiv.org/abs/2606.17478)

## 内容

arXiv:2606.17478v2 Announce Type: replace-cross
Abstract: As LLMs acquire stronger reasoning capabilities, deceptive behavior becomes an increasingly serious safety concern. Existing deception monitors typically either score visible transcripts or derive scalar probe scores from representation vectors, leaving little inspectable evidence about why a response is suspicious. We introduce StateWitness, an audit decoder for deception monitoring. It reads a target model's hidden states to answer audit queries and produce confession-style reports of potential failures or violations. We evaluate generalization beyond the decoder's audit training data across two target reasoning models and seven deception datasets. StateWitness achieves 0.916 mean AUROC, with relative gains of 11.6% and 25.0% over the best black-box and activation-probe baselines, respectively, under the same evaluation protocol. When combined with existing monitors, StateWitness reduces missed deceptive examples in simple threshold ensembles. Beyond scalar detection, the decoder returns query-level answers, schema reports, and token- or sentence-level evidence traces for human inspection. We envision StateWitness as one monitoring layer in a broader defense-in-depth strategy.
