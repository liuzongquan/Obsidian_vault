---
title: "Make-It-Poseable: Feed-forward Latent Posing Model for 3D Characters"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 73
published: "2026-11-20T13:00:00+08:00"
link: "https://arxiv.org/abs/2512.16767"
tags: ["角色摆姿", "潜空间变换", "前馈模型"]
---

# Make-It-Poseable: Feed-forward Latent Posing Model for 3D Characters

提出免蒙皮的前馈潜空间摆姿框架Make-It-Poseable，直接对紧凑潜表示做形变重建。

[阅读原文](https://arxiv.org/abs/2512.16767)

## 内容

arXiv:2512.16767v4 Announce Type: replace
Abstract: Posing 3D characters is a fundamental task in computer graphics. However, existing paradigms, ranging from traditional auto-rigging to recent pose-conditioned generative models, frequently struggle with inaccurate skinning weights, fixed mesh topologies, and poor pose conformance. These challenges have become particularly pronounced with the recent explosion of AI-generated 3D assets, which often exhibit flawed structures and fused geometry. To address these issues, we introduce \textbf{Make-It-Poseable}, a novel feed-forward framework that reformulates character posing as a skinning-free latent-space transformation problem. By decoupling shape deformation from the constraints of fixed mesh connectivity, our method directly operates on compact latent representations to reconstruct characters in target poses. To achieve this, our framework integrates a latent posing transformer for shape manipulation, a dense pose representation for fine-grained control, and an adaptive completion module optimized via a bipartite-matched latent loss to robustly handle topological changes. Extensive experiments demonstrate that our method significantly outperforms existing baselines in posing quality. Furthermore, our design shows promising generalization to diverse morphologies such as quadrupeds in our qualitative tests, and supports various 3D authoring applications such as part replacement and refinement.
