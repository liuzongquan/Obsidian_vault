---
title: "Verify-Before-Fuse: Cross-Modal Compatibility Verification and Adaptive Fusion for In-the-Wild Multimodal Depression Detection"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 76
published: "2026-12-02T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.01813"
tags: ["VeriFuse", "抑郁检测", "多模态融合"]
---

# Verify-Before-Fuse: Cross-Modal Compatibility Verification and Adaptive Fusion for In-the-Wild Multimodal Depression Detection

提出先验证后融合框架VeriFuse，用高斯证据估计与跨模态兼容性验证再自适应融合；在D-Vlog和LMVD上优于现有多模态抑郁检测方法。

[阅读原文](https://arxiv.org/abs/2612.01813)

## 内容

arXiv:2612.01813v1 Announce Type: new
Abstract: In-the-wild multimodal depression detection from vlogs is challenged by unreliable and incompatible evidence across modalities. Existing fusion methods typically follow a Fusion-First paradigm, implicitly assuming that available modalities are suitable for direct fusion, which can amplify noisy signals or conflicting cues. Motivated by the multisensory inference mechanism in cognitive neuroscience, which suggests that the brain assesses individual sensory reliability and cross-modal consistency before integration, we propose VeriFuse, a Verify-Before-Fuse framework that evaluates whether cross-modal evidence supports integration before fusion. VeriFuse models modality-specific distributions via Gaussian Evidence Estimation and assesses their consistency through Cross-Modal Compatibility Verification. Based on the verified evidence relation, Adaptive Fusion softly routes between a consensus candidate and a reliability-weighted fallback candidate. Finally, Fusion-State-Aware Prediction leverages the verified fusion state to detect depression. Extensive experiments on D-Vlog and LMVD demonstrate that VeriFuse consistently outperforms state-of-the-art methods, with comprehensive analyses validating the effectiveness and robustness of the proposed Verify-Before-Fuse framework.
