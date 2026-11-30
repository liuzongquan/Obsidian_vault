---
title: "Robust vessel trajectory prediction under long missing gaps"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 73
published: "2026-11-30T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.37036"
tags: ["DIDAM-Net", "AIS", "轨迹预测"]
---

# Robust vessel trajectory prediction under long missing gaps

提出DIDAM-Net，学习软注意力掩码下调不可靠插补观测权重，在AIS长缺失间隔下降低轨迹预测误差。

[阅读原文](https://arxiv.org/abs/2611.37036)

## 内容

arXiv:2611.37036v1 Announce Type: cross
Abstract: Automatic Identification System (AIS) streams often contain long consecutive missing gaps that break trajectory continuity and complicate vessel trajectory prediction. Existing missing-aware models leave these gaps unfilled, using techniques such as padding or attention masking, but their performance deteriorates as observations become sparse. In contrast, imputation-aware models fill missing gaps and incorporate imputation indicators, alleviating data scarcity but risking error propagation when imputed observations attend to one another across extended gaps. To address these challenges, this study proposes the Dynamic Imputation-Discounting Attention Mask Network (DIDAM-Net) for AIS trajectory prediction. DIDAM-Net learns a soft attention mask from missing-value patterns and contextual information to adaptively down-weight unreliable imputed observations, allowing them to provide auxiliary information without dominating prediction. By preserving trajectory continuity while limiting the influence of imputation errors, DIDAM-Net improves prediction accuracy under consecutive missing gaps. Experiments on real-world AIS data demonstrate that DIDAM-Net consistently reduces prediction errors and maintains robust performance under severe data sparsity and across different imputation schemes.
