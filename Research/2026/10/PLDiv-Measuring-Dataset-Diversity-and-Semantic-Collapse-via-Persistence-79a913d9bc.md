---
title: "PLDiv: Measuring Dataset Diversity and Semantic Collapse via Persistence Landscapes"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 77
published: "2026-10-15T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.14031"
tags: ["PLDiv", "持久景观", "语义坍塌"]
---

# PLDiv: Measuring Dataset Diversity and Semantic Collapse via Persistence Landscapes

提出基于持久景观的多样性度量PLDiv，从几何表示刻画数据集结构组织，在文本生成与图像嵌入的内在多样性及语义坍塌检测上表现有竞争力并与多样性标签强一致。

[阅读原文](https://arxiv.org/abs/2610.14031)

## 内容

arXiv:2610.14031v1 Announce Type: cross
Abstract: Modern data pipelines increasingly combine human-created and human-curated data with AI-generated data for model training and evaluation. As datasets grow, they often add semantically redundant samples rather than expanding semantic coverage, which deteriorates the quality of the whole dataset. Existing diversity metrics primarily summarize lexical variation, entropy, or pairwise similarity, but provide limited characterization of the shape of the underlying data distribution. In this paper, we propose PLDiv, a diversity metric derived from persistence landscapes that quantifies the structural organization of a dataset from its geometric representation. PLDiv summarizes how data neighborhoods evolve as nearby samples progressively connect, producing an interpretable scalar measure of structural diversity without requiring task-specific supervision. Whether measuring intrinsic diversity in text generations or image embeddings, or detecting semantic collapse in instruction datasets and reasoning trajectories, PLDiv performs competitively against evaluated baselines and aligns strongly with diversity labels during semantic collapse. Consequently, it effectively supports applications in synthetic data monitoring, dataset construction, data augmentation, and generative model evaluation.
