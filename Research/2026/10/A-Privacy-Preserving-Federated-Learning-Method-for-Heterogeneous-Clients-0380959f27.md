---
title: "A Privacy-Preserving Federated Learning Method for Heterogeneous Clients"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 77
published: "2026-10-20T12:00:00+08:00"
link: "https://arxiv.org/abs/2511.06064"
tags: ["PPML-Hybrid", "同态加密", "差分隐私"]
---

# A Privacy-Preserving Federated Learning Method for Heterogeneous Clients

提出PPML-Hybrid，让异构客户端按算力选择同态加密或差分隐私，在组学数据上平衡精度与开销。

[阅读原文](https://arxiv.org/abs/2511.06064)

## 内容

arXiv:2511.06064v2 Announce Type: replace-cross
Abstract: Federated Learning (FL) with Differential Privacy (DP) can ensure the protection of healthcare data privacy against malicious user attacks. However, FL with the DP method faces an inherent trade-off: stronger privacy protection degrades predictive accuracy due to injected noise. On the other hand, Homomorphic Encryption (HE) enables computations on encrypted data and the aggregation of encrypted gradients without introducing DP-induced noise, thereby potentially increasing the predictive accuracy. However, it may increase the computation cost. To improve the predictive accuracy while considering the computational ability of heterogeneous clients, we propose a Privacy-Preserving Machine Learning (PPML)-Hybrid method. In the proposed PPML-Hybrid method, clients distributedly select either HE or DP based on their computational resources, so that HE clients contribute noise-free updates while DP clients reduce computational overhead. Meanwhile, clients with high computational resources can flexibly adopt HE or DP according to their privacy needs. Performance evaluation on omics datasets shows that our proposed method achieves comparable predictive accuracy while significantly reducing computation time relative to HE-only. Additionally, it outperforms DP-only methods under equivalent or stricter privacy budgets.
