---
title: "SGNNBench: A Holistic Evaluation of Spiking Graph Neural Network on Large-scale Graphs"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 77
published: "2026-12-03T13:00:00+08:00"
link: "https://arxiv.org/abs/2509.21342"
tags: ["SGNNBench", "脉冲GNN", "基准"]
---

# SGNNBench: A Holistic Evaluation of Spiking Graph Neural Network on Large-scale Graphs

发布统一基准评测10种脉冲图神经网络，覆盖24个数据集并揭示被忽视的能耗瓶颈。

[阅读原文](https://arxiv.org/abs/2509.21342)

## 内容

arXiv:2509.21342v2 Announce Type: replace-cross
Abstract: Graph Neural Networks (GNNs), as representative deep models designed for graph data, effectively learn graph topological information and push the performance boundaries across various graph tasks. However, the computational and memory burden of GNNs poses significant challenges for scaling to large real-world graphs. Spiking Graph Neural Networks (SGNNs), which integrate biologically plausible learning via unique spike-based neurons, have emerged as a promising energy-efficient alternative. Different layers communicate with sparse and binary spikes, which facilitates computation and storage of intermediate graph representations. Despite the proliferation of SGNNs proposed in recent years, there is no systematic benchmark to explore the basic design principles of these brain-inspired networks on graph data. To bridge this gap, we present SGNNBench to quantify progress in the field of SGNNs. Specifically, we thoroughly investigate the design space of SGNNs to facilitate the development of a general SGNN paradigm. Regarding efficiency, we empirically compare these baselines w.r.t. model size, memory usage and theoretical energy consumption to reveal previously overlooked energy bottlenecks. Finally, SGNNBench establishes a unified and reliable benchmark to comprehensively evaluate 10 state-of-the-art SGNNs across 24 datasets covering diverse graph settings and tasks.
