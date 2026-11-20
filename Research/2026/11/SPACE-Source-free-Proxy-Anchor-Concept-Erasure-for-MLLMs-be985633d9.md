---
title: "SPACE: Source-free Proxy Anchor Concept Erasure for MLLMs"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 82
published: "2026-11-20T13:00:00+08:00"
link: "https://arxiv.org/abs/2606.09868"
tags: ["SPACE", "多模态遗忘", "无源数据"]
---

# SPACE: Source-free Proxy Anchor Concept Erasure for MLLMs

提出首个面向MLLM的无源数据遗忘框架SPACE，六数据集上接近依赖数据的SOTA。

[阅读原文](https://arxiv.org/abs/2606.09868)

## 内容

arXiv:2606.09868v2 Announce Type: replace-cross
Abstract: As Multimodal Large Language Models (MLLMs) face growing privacy risks and regulatory constraints, machine unlearning (MU) has emerged as a crucial solution for removing sensitive data while preserving model performance. However, existing MU methods typically rely on visual data of the target concepts, which is often unavailable due to strict data retention policies, thus creating a demand for source-free unlearning approaches that operate without access to the target data. In this work, we propose Source-free Proxy Anchor Concept Erasure (SPACE), the first source-free unlearning framework specialized for MLLMs. SPACE consists of two stages: (1) Text-Guided Proxy Anchor Selection (TPAS), which retrieves semantically aligned proxy anchors from the shared feature space. (2) Dual-Constraint Semantic Isolation (DCSI), which optimizes these anchors to indirectly erase target concepts. DCSI confines updates to the null space of retained knowledge, ensuring structural integrity. We theoretically prove that SPACE strictly bounds the perturbation on retained knowledge and maximizes feature spectral entropy, thereby maintaining the model's performance. Furthermore, extensive experiments across six datasets show that SPACE achieves performance comparable to that of state-of-the-art data-dependent methods, validating its effectiveness in source-free MU scenarios. The source code will be released.
