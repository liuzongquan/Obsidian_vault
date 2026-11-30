---
title: "Sparse Visual Aggregation and Direction-Aware Temporal Encoding for Zero-Shot Neural Visual Decoding"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 73
published: "2026-11-30T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.23991"
tags: ["视觉解码", "EEG", "零样本检索"]
---

# Sparse Visual Aggregation and Direction-Aware Temporal Encoding for Zero-Shot Neural Visual Decoding

提出稀疏视觉聚合与方向感知时序编码的零样本神经视觉解码框架，THINGS-EEG上top-1达92.5%。

[阅读原文](https://arxiv.org/abs/2611.23991)

## 内容

arXiv:2611.23991v3 Announce Type: replace
Abstract: Brain-computer interfaces aim to establish direct communication between neural activity and external systems, making reliable interpretation of brain signals an important engineering problem. In this context, neural visual decoding seeks to infer visual information from neural activity by learning a mapping between brain responses and the corresponding visual stimuli. Our brain primarily follows a hierarchical pathway to process visual information captured by the eye. However, neural representations learned by existing methods differ fundamentally from those produced by the biological visual system. To bridge this gap and mimic the human vision hierarchy, we introduce Sparse Visual Aggregation and Direction-Aware Temporal Encoding for Zero-Shot Neural Visual Decoding. This framework aligns neural visual representations by jointly modeling early visual processes via fovea- and multi-scale difference-of-Gaussians transformations. To align the semantic information with neural information, it extracts multiple intermediate representations of the image at multiple depths and passes them through the Residual Gated Adapter Mechanism. To study the temporal dynamics of neural signals, the Direction-aware Multi-Scale Temporal Attention Encoder is introduced to align the learned neural representation with the final visual representation. The proposed framework achieves 92.5% top-1 and 99.27% top-5 accuracy in the intra-subject setting on the THINGS-EEG dataset, and 50.25% and 75% top-1 and top-5 accuracy in the THINGS-MEG dataset, respectively. These results indicate that combining biologically motivated visual representations with the structured modalities of neural dynamics improves cross-modal alignment and zero-shot image retrieval.
