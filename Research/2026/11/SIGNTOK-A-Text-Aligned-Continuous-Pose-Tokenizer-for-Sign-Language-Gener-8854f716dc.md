---
title: "SIGNTOK: A Text-Aligned Continuous Pose Tokenizer for Sign Language Generation"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 78
published: "2026-11-24T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.23944"
tags: ["SIGNTOK", "手语生成", "姿态分词器"]
---

# SIGNTOK: A Text-Aligned Continuous Pose Tokenizer for Sign Language Generation

提出文本对齐的连续姿态分词器SIGNTOK，将同句跨签手最近邻比例从2%提升至82%。

[阅读原文](https://arxiv.org/abs/2611.23944)

## 内容

arXiv:2611.23944v2 Announce Type: replace
Abstract: Text-conditioned sign language generation (SLG) depends not only on the generator but also on the space in which signing is generated. Existing approaches generate directly in pose space, in quantized code spaces, or in learned latent spaces trained for reconstruction. We find that these spaces are organized largely by signer identity rather than linguistic content: on CSL-Daily, a test clip's nearest neighbor in raw pose space is the same sentence signed by another person in only 2% of cases. To address this, we propose SIGNTOK, a continuous pose tokenizer whose latent space is shaped by three training-only heads: a kinematics head that predicts motion dynamics, a sentence-level head that aligns signing with the overall text, and a word-level head that aligns short motion windows with content words. Together, these objectives raise the same-sentence cross-signer nearest-neighbor rate to 82%. On three sign language benchmarks, the same generator trained in the SIGNTOK latent instead of pose space raises back-translation BLEU-4 in five of six benchmark-scorer settings at comparable joint accuracy, and word-level alignment gives higher back-translation scores than sentence-level alignment on every benchmark.
