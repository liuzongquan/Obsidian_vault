---
title: "SIMB: Self-Improving Cross-Modal Distillation via a Mixture-of-Bridges without Forgetting"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 78
published: "2026-12-02T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.02025"
tags: ["SIMB", "跨模态蒸馏", "Omni MLLM"]
---

# SIMB: Self-Improving Cross-Modal Distillation via a Mixture-of-Bridges without Forgetting

提出SIMB，通过可学习桥接专家模块与跨模态自蒸馏，为全模态模型新增模态且不遗忘原有能力。

[阅读原文](https://arxiv.org/abs/2612.02025)

## 内容

arXiv:2612.02025v1 Announce Type: new
Abstract: Multimodal large language models (MLLMs) have evolved into Omni MLLMs that understand and generate text, images, and speech. However, extending an existing MLLM with a new modality often causes catastrophic forgetting, degrading its existing capabilities. Moreover, the growing number of input-output modality combinations makes it difficult to collect sufficient paired training data for each combination. As a result, an MLLM extended with new modalities struggles with cross-modal alignment in tasks such as speech-to-image (S2I) generation, where speech-image pairs are scarce, despite better performance on speech-to-text (S2T) and text-to-image (T2I) generation. To address these challenges, we propose SIMB, a Self-Improving Cross-Modal Distillation method via a Mixture-of-Bridges without Forgetting for Omni MLLMs. Its Mixture-of-Bridges (MoB) architecture connects frozen modality experts through separate learnable bridges, enabling new modality combinations without degrading existing capabilities. To extract more informative supervision from limited paired data, Cross-Modal Self-Distillation uses the experts' well-trained pathways as teachers and new cross-modal pathways formed through learnable bridges as students, aligning the students with the teachers' output distributions. Difficulty-Aware Dynamic Self-Augmentation further alleviates data scarcity by generating additional training samples and dynamically selecting those with large teacher-student discrepancies. Extensive experiments show that SIMB preserves existing capabilities, outperforms competing models on data-scarce cross-modal tasks, and matches or surpasses cascaded inference without intermediate text conversion.
