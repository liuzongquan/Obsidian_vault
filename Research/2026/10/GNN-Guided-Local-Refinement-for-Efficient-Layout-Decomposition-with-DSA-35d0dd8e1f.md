---
title: "GNN-Guided Local Refinement for Efficient Layout Decomposition with DSA-MP"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 72
published: "2026-10-17T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.22214"
tags: ["DSA-MP", "版图分解", "图神经网络"]
---

# GNN-Guided Local Refinement for Efficient Layout Decomposition with DSA-MP

构建含DSA模板边距约束的冲突图模型，并用GNN引导局部细化实现更快版图分解。

[阅读原文](https://arxiv.org/abs/2610.22214)

## 内容

arXiv:2610.22214v1 Announce Type: new
Abstract: Multiple patterning lithography (MPL) has been widely used to improve lithography resolution in advanced nodes, but it faces cost limits as feature sizes shrink. Directed self-assembly (DSA) offers a cost-effective complement, extending the resolution of optical lithography to sub-10 nm and beyond. Integrating DSA into MPL (DSA-MP) further enhances the resolution of contact/via patterning. Nevertheless, growing design complexity exposes the limits of existing decomposition methods, which struggle to balance solution quality and runtime, and neglect edge-to-edge spacing constraints of DSA templates, compromising manufacturability. To address these issues, we introduce a new conflict graph model capturing the previously overlooked constraints and develop a local refinement strategy powered by the graph neural network, enabling efficient and scalable layout decomposition. Experiments demonstrate that our method achieves higher solution quality with faster convergence than state-of-the-art methods, while maintaining robustness across layout scales, design styles, technology nodes, and varying mask counts.
