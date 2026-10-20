---
title: "Authenticated Contradictions from Desynchronized Provenance and Watermarking"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 76
published: "2026-10-20T12:00:00+08:00"
link: "https://arxiv.org/abs/2603.02378"
tags: ["C2PA", "水印冲突", "内容溯源"]
---

# Authenticated Contradictions from Desynchronized Provenance and Watermarking

形式化并提出Integrity Clash：C2PA清单声称人类创作而像素水印标记AI生成且各自校验通过，提出跨层审计协议在3500张图上达100%分类准确率。

[阅读原文](https://arxiv.org/abs/2603.02378)

## 内容

arXiv:2603.02378v3 Announce Type: replace-cross
Abstract: Cryptographic provenance standards such as C2PA and invisible watermarking are positioned as complementary defenses for content authentication, yet the two verification layers are technically independent: neither conditions on the output of the other. This work formalizes and empirically demonstrates the $\textit{Integrity Clash}$, a condition in which a digital asset carries a cryptographically valid C2PA manifest asserting human authorship while its pixels simultaneously carry a watermark identifying it as AI-generated, with both signals passing their respective verification checks in isolation. We construct metadata washing workflows that produce these authenticated fakes through standard editing pipelines, requiring no cryptographic compromise, only the semantic omission of a single assertion field permitted by the current C2PA specification. To close this gap, we propose a cross-layer audit protocol that jointly evaluates provenance metadata and watermark detection status, achieving 100% classification accuracy across 3,500 test images spanning four conflict-matrix states and three realistic perturbation conditions. Our results demonstrate that the gap between these verification layers is unnecessary and technically straightforward to close.
