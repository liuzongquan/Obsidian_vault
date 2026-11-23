---
title: "MODULE: A Mutual-Promoting Deep Unfolding Framework Towards Degradation-Robust Multi-modal Image Fusion"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 72
published: "2026-11-23T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.27269"
tags: ["多模态融合", "退化鲁棒", "深度展开"]
---

# MODULE: A Mutual-Promoting Deep Unfolding Framework Towards Degradation-Robust Multi-modal Image Fusion

提出互促深度展开框架，将退化鲁棒融合建模为联合优化并展开为多阶段可解释网络。

[阅读原文](https://arxiv.org/abs/2611.27269)

## 内容

arXiv:2611.27269v1 Announce Type: new
Abstract: Multi-modal image fusion is crucial for comprehensive scene representation, yet real-world degradations compromise its efficacy, necessitating degradation-robust fusion paradigms. Existing degradation-robust multi-modal image fusion methods are often hindered by cascaded sub-optimal solution or black-box opacity. To address these challenges, we propose a theory-inspired mutual-promoting deep unfolding framework. It reformulates degradation-robust image fusion as a joint optimization problem, utilizing the degradation model and modality generation mechanism to explicitly model both single-task priors and cross-task dependencies. By decomposing the complex multi-task optimization problem into task-related iterative subproblems, the framework establishes a bidirectional reciprocal information flow between restoration and fusion. This process is further unfolded into a multi-stage deep neural network, where each component explicitly corresponds to a specific mathematical operation. In our framework, the fused cross-modal prior actively regularizes the ill-posed restoration, while the purified modality features continuously refine the fusion output. It ensures a transparent architecture that combines the merits of both model-based and data-driven methodologies. Extensive experiments demonstrate that our paradigm achieves state-of-the-art performance while providing superior interpretability. The code is publicly available at https://github.com/Meskend/MODULE.
