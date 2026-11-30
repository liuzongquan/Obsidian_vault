---
title: "NaVIDA: Vision-Language Navigation with Inverse Dynamics Augmentation"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 83
published: "2026-11-30T13:00:00+08:00"
link: "https://arxiv.org/abs/2601.18188"
tags: ["NaVIDA", "视觉语言导航", "逆动力学"]
---

# NaVIDA: Vision-Language Navigation with Inverse Dynamics Augmentation

提出NaVIDA逆动力学增强视觉语言导航，3B参数优于8B方法并完成真实机器人验证。

[阅读原文](https://arxiv.org/abs/2601.18188)

## 内容

arXiv:2601.18188v3 Announce Type: replace-cross
Abstract: Vision-and-Language Navigation (VLN) requires agents to interpret natural language instructions and act coherently in visually rich environments. Effective navigation requires understanding how actions transform future visual observations. However, most existing methods either learn reactive state-action mappings or model dynamics through future visual prediction. The former lacks explicit action-grounded visual dynamics understanding, while the latter requires predicting high-dimensional visual features that are only indirectly related to navigation decisions. To address this limitation, we introduce \textsc{NaVIDA} ($\textbf{Nav}igation$ with $\textbf{I}nverse$ $\textbf{D}ynamics$ $\textbf{A}ugmentation$), an action-centric dynamics learning framework that represents visual transitions directly in the navigation action space with inverse dynamics. By jointly optimizing visual dynamics understanding and instruction-conditioned action prediction in a shared representation, \textsc{NaVIDA} provides structured supervision that improves navigation stability and consistency. To structure this supervision and extend the effective planning range, \textsc{NaVIDA} employs hierarchical probabilistic action chunking (HPAC), which organizes trajectories into multi-step chunks and provides discriminative, longer-range visual-change cues. Extensive experiments show that \textsc{NaVIDA} achieves superior navigation performance compared to state-of-the-art methods with fewer parameters (3B vs. 8B). Real-world robot evaluations further validate the practical feasibility and effectiveness of our approach. Code is available at $\href{https://github.com/waynechu1021/NAVIDA}{here}$.
