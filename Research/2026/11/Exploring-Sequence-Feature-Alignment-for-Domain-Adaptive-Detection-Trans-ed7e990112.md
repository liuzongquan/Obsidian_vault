---
title: "Exploring Sequence Feature Alignment for Domain Adaptive Detection Transformers"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 66
published: "2026-11-05T13:00:00+08:00"
link: "https://arxiv.org/abs/2107.12636"
tags: ["SFA", "域自适应检测", "检测Transformer"]
---

# Exploring Sequence Feature Alignment for Domain Adaptive Detection Transformers

为检测Transformer提出序列特征对齐方法SFA，含域查询与token级对齐及二部匹配一致性损失。

[阅读原文](https://arxiv.org/abs/2107.12636)

## 内容

arXiv:2107.12636v5 Announce Type: replace
Abstract: Detection transformers have recently shown promising object detection results and attracted increasing attention. However, how to develop effective domain adaptation techniques to improve its cross-domain performance remains unexplored and unclear. In this paper, we delve into this topic and empirically find that direct feature distribution alignment on the CNN backbone only brings limited improvements, as it does not guarantee domain-invariant sequence features in the transformer for prediction. To address this issue, we propose a novel Sequence Feature Alignment (SFA) method that is specially designed for the adaptation of detection transformers. Technically, SFA consists of a domain query-based feature alignment (DQFA) module and a token-wise feature alignment (TDA) module. In DQFA, a novel domain query is used to aggregate and align global context from the token sequence of both domains. DQFA reduces the domain discrepancy in global feature representations and object relations when deploying in the transformer encoder and decoder, respectively. Meanwhile, TDA aligns token features in the sequence from both domains, which reduces the domain gaps in local and instance-level feature representations in the transformer encoder and decoder, respectively. Besides, a novel bipartite matching consistency loss is proposed to enhance the feature discriminability for robust object detection. Experiments on three challenging benchmarks show that SFA outperforms state-of-the-art domain adaptive object detection methods. Code has been made available at: https://github.com/encounter1997/SFA.
