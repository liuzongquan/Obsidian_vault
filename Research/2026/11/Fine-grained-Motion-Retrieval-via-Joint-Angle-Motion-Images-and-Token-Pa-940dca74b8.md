---
title: "Fine-grained Motion Retrieval via Joint-Angle Motion Images and Token-Patch Late Interaction"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 80
published: "2026-11-03T13:00:00+08:00"
link: "https://arxiv.org/abs/2603.09930"
tags: ["动作检索", "关节角图像", "MaxSim"]
---

# Fine-grained Motion Retrieval via Joint-Angle Motion Images and Token-Patch Late Interaction

提出关节角伪图像表示与token级后期交互，提升文本-动作检索精度并提供可解释对应。

[阅读原文](https://arxiv.org/abs/2603.09930)

## 内容

arXiv:2603.09930v3 Announce Type: replace
Abstract: Text-motion retrieval aims to learn a semantically aligned latent space between natural language descriptions and 3D human motion skeleton sequences, enabling bidirectional search across the two modalities. Most existing methods use a dual-encoder framework that compresses motion and text into global embeddings, discarding fine-grained local correspondences, and thus reducing accuracy. Additionally, these global-embedding methods offer limited interpretability of the retrieval results. To overcome these limitations, we propose an interpretable, joint-angle-based motion representation that maps joint-level local features into a structured pseudo-image, compatible with pre-trained Vision Transformers. For text-to-motion retrieval, we employ MaxSim, a token-wise late interaction mechanism, and enhance it with Masked Language Modeling regularization to foster robust, interpretable text-motion alignment. Extensive experiments on HumanML3D and KIT-ML show that our method outperforms state-of-the-art text-motion retrieval approaches while offering interpretable fine-grained correspondences between text and motion. The code is available in the supplementary material.
