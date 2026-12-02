---
title: "Epistemically Gated Chrono-Topological Visual Memory for Physical-World Multimodal Reasoning"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 78
published: "2026-12-02T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.01396"
tags: ["VPR检索", "视觉记忆", "多模态推理"]
---

# Epistemically Gated Chrono-Topological Visual Memory for Physical-World Multimodal Reasoning

将视觉地点识别重构为时序拓扑视觉记忆，用子图扩展、尺度不变冲突门与冲突感知LoRA校准，在CHRONOVPR-VQA上较朴素方案提升约25-27点。

[阅读原文](https://arxiv.org/abs/2612.01396)

## 内容

arXiv:2612.01396v1 Announce Type: new
Abstract: Multimodal Large Language Models (MLLMs) excel at interpreting visible content within isolated images but face an irreducible observational horizon in physical environments when reasoning about occluded objects, out-of-field-of-view (out-of-FoV) surroundings, or multi-year urban evolution. While Visual Place Recognition (VPR) offers a natural retrieval-augmented remedy, our systematic audit across 17 VPR backbones exposes three violated premises in naive top-1 appearance lookup: i) the Similarity-Complementarity Paradox, where appearance-maximizing retrieval returns visually redundant same-heading views; ii) Perceptual-Aliasing Poisoning, where false positives corrupt MLLM cross-attention while zero-shot models fail to interpret uncalibrated geometric cues; and iii) Geometric-Semantic Decoupling, where vision-language encoders suffer severe localization failure alongside cross-backbone similarity scale shifts. To resolve these tensions, we reformulate VPR into an epistemically gated chrono-topological visual memory comprising: Chrono-Topological Sub-Graph Expansion (CTSE), decoupling physical place anchoring from intent-guided angular and temporal traversal; a Scale-Invariant Neural Visual Conflict Resolution Gate, verifying cross-view 4\*4 patch correlations independent of retriever similarity scales; and Conflict-Aware LoRA Calibration, physically suppressing unreliable retrievals while aligning multimodal reasoning. Evaluated on CHRONOVPR-VQA-our strictly blind-filtered benchmark of 30,113 places across six datasets-our plug-and-play framework yields +25.59% to +27.18% universal gains over naive VPR+MLLM across 17 methods, peaking at 73.75% accuracy with MegaLoc. Crucially, we uncover an Epistemic Compensation Law, compressing a 44.29-point retrieval Recall@1 spread into 2.59 points of downstream VQA variance and halving degradation under 80% aliasing corruption.
