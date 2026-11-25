---
title: "TopoCryptoEEG: End-to-End Encrypted Framework for Brainprint Authentication"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 72
published: "2026-11-25T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.31801"
tags: ["全同态加密", "EEG脑纹认证", "隐私保护"]
---

# TopoCryptoEEG: End-to-End Encrypted Framework for Brainprint Authentication

提出全同态加密EEG脑纹认证框架，在密文端完成特征提取与匹配，较基线平均加速超18倍。

[阅读原文](https://arxiv.org/abs/2611.31801)

## 内容

arXiv:2611.31801v1 Announce Type: cross
Abstract: Brainprint authentication enables continuous identity verification, but EEG data are privacy-sensitive. Existing feature-level encrypted authentication (FLEA) schemes protect extracted features under a trusted-client assumption. We show theoretically and empirically that a compromised client with access to plaintext query features and continuous authentication scores can exactly recover a registered template after finitely many interactions. To address this risk, we propose TopoCryptoEEG, a homomorphic-encryption-based framework that encrypts preprocessed EEG data at the client and performs feature extraction, template matching, score computation, and threshold centering on ciphertexts at the server. This extends protection from extracted features to preprocessed EEG data and removes the client-side plaintext-feature interface exploited by the attack. For efficient encrypted authentication, we develop Multi-Window Topology-Aware Encoding (MWTE) and a Topographic Branch Model with Linear Fusion (TopoFuse-MLP) to preserve EEG spatial information while limiting multiplicative depth. Query-Patch Coordinate Packing (QPCP) and Lane-Preserving BSGS Evaluation (LP-BSGS) further reduce ciphertext operations. Experiments on HGD and BCICIV-2a show high authentication accuracy, with homomorphic computation taking 1-2 s on CPUs and about 14 ms on GPUs. TopoCryptoEEG achieves over 18x average speedup over the EER (IMWUT 2025) baseline, supporting practical privacy-preserving brainprint authentication.
