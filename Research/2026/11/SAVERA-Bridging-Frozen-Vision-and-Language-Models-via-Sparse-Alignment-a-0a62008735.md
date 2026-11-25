---
title: "SAVERA: Bridging Frozen Vision and Language Models via Sparse Alignment and Visual Evidence Reuse"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 78
published: "2026-11-25T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.32828"
tags: ["SAVERA", "稀疏对齐", "视觉证据复用"]
---

# SAVERA: Bridging Frozen Vision and Language Models via Sparse Alignment and Visual Evidence Reuse

提出SAVERA通过稀疏对齐与视觉证据残差融合连接冻结视觉和语言模型。

[阅读原文](https://arxiv.org/abs/2611.32828)

## 内容

arXiv:2611.32828v1 Announce Type: new
Abstract: Independently pretrained vision and language models may learn shared structures of the same underlying world, providing a foundation for combining them to build multimodal capabilities. However, a key challenge remains in aligning cross-modal feature representations while preserving access to visual information before and after language adaptation. To this end, we propose sparse alignment with visual evidence-guided residual adaptation (SAVERA), a framework that combines frozen vision and language models through bidirectional alignment in a shared sparse space and prompt-guided residual fusion. Specifically, we first present shared-space projection, activation reconstruction and encoding (SPARE), which represents original visual, adapted visual, and textual features through shared soft-gated sparse encoding, with branch-specific reconstruction to preserve their respective information. Second, we devise bridge--text embedding and activation matching (BEAM), a bidirectional cross-modal alignment module that aligns adapted visual and textual features at both the sample and neuron levels, establishing fine-grained cross-modal correspondence. Finally, we introduce prompt-conditioned residual integration of vision and adapted features (PRIVA), a prompt-guided residual fusion module that models vision--language interactions through gating and attention and integrates complementary information from original and adapted representations through residual fusion. Extensive experiments show that SAVERA achieves competitive performance on image captioning and visual question answering while reducing object hallucination.
