---
title: "BRepA: Graph-Based B-Rep Pretraining for Unified CAD Understanding and Generation"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 85
published: "2026-11-18T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.22903"
tags: ["BRepA", "CAD预训练", "图表示"]
---

# BRepA: Graph-Based B-Rep Pretraining for Unified CAD Understanding and Generation

论文提出BRepA图自监督预训练，仅用1%标注使分割mIoU提升32.52%，并加速CAD扩散生成训练近2倍。

[阅读原文](https://arxiv.org/abs/2611.22903)

## 内容

arXiv:2611.22903v1 Announce Type: new
Abstract: Boundary representation (B-Rep) of CAD models encodes geometric primitives and their relations as a graph structure, enabling efficient shape modeling within CAD software. Learning on B-Reps for downstream tasks, such as segmentation and novel shape generation, requires specialized neural network designs. Moreover, performance improvements and accelerated training can be achieved with effective pretraining strategies, which is particularly important for tasks with limited labeled B-Rep data. In this paper, we introduce BRepA, a unified self-supervised pretraining framework that explicitly reconstructs both the geometry and topology of B-Rep objects via graph-based modeling. By learning from large-scale unlabeled CAD data only once, BRepA produces representations that generalize across tasks and significantly enhance both discriminative and generative learning. On segmentation tasks, BRepA demonstrates remarkable data efficiency. For instance, with only 1% labeled samples, BRepA pretraining improves mIoU by 32.52% compared to models trained from scratch. On generative tasks, aligning diffusion model representations with pretrained BRepA features substantially accelerates convergence, achieving nearly 2 times faster training while improving generation quality under the same computational budget, despite the diffusion model being roughly 20 times larger than BRepA. Overall, our results show that geometry- and topology-aware B-Rep pretraining provides a powerful foundation for both understanding and generating CAD structures, serving as a versatile representation backbone for diverse downstream applications. We will release the code to facilitate future research.
