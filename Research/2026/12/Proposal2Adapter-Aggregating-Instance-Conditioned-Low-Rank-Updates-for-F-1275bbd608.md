---
title: "Proposal2Adapter: Aggregating Instance-Conditioned Low-Rank Updates for Few-Shot Test-Time Domain Adaptation"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 74
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.38292"
tags: ["Proposal2Adapter", "测试时适配", "低秩更新"]
---

# Proposal2Adapter: Aggregating Instance-Conditioned Low-Rank Updates for Few-Shot Test-Time Domain Adaptation

提出无梯度超网络框架，由支持集直接生成目标域适配器，iWildCam上macro-F1达39.22。

[阅读原文](https://arxiv.org/abs/2611.38292)

## 内容

arXiv:2611.38292v1 Announce Type: new
Abstract: Few-shot test-time domain adaptation seeks to adapt a pretrained model to a new domain using only a small unlabeled support set. Existing approaches often require test-time optimization or construct target updates by combining a pre-fitted collection of source-domain adapters. We introduce Proposal2Adapter, an amortized, gradient-free framework that generates a target-domain adapter through a hypernetwork. We study two permutation-invariant synthesis rules. Decode-aggregate decodes one low-rank update proposal per support example and averages the completed updates, whereas aggregate-decode first averages support codes and then decodes a single update. With linear factor decoders, decode-aggregate depends on the empirical second moment of the support codes and can represent updates of rank up to $|\mathcal S|r$, while aggregate-decode depends on the mean code and remains rank at most $r$. We train episodically across labeled source domains and evaluate on iWildCam, FMoW, and PovertyMap from WILDS, as well as held-out manipulation tasks from LIBERO. On iWildCam, aggregate-decode achieves 39.22 macro-F1 with ViT-B/16, the strongest result among the compared same-backbone methods. Controlled studies show that OOD performance and support-dependent specialization improve as source supervision becomes richer and better aligned with support-identifiable variation. These results establish direct support-to-adapter generation as a scalable approach to few-shot test-time adaptation and reveal how aggregation order and source-domain richness shape adapter capacity and support-dependent specialization.
