---
title: "InfoTaxa: Information-Calibrated Label-Free Clustering for Fine-Grained Visual Taxonomy"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 70
published: "2026-12-02T13:00:00+08:00"
link: "https://arxiv.org/abs/2609.17218"
tags: ["InfoTaxa", "聚类诊断", "BIOSCAN-5M"]
---

# InfoTaxa: Information-Calibrated Label-Free Clustering for Fine-Grained Visual Taxonomy

提出信息校准的无标签聚类诊断，结合聚类效率与辅助模态增益，在BIOSCAN-5M上显示物种级聚类受聚类方法与表征双重限制。

[阅读原文](https://arxiv.org/abs/2609.17218)

## 内容

arXiv:2609.17218v2 Announce Type: replace
Abstract: Label-free clustering of frozen visual representations can recover broad category structure, but poor fine-grained clustering does not reveal whether the limitation lies in the clustering algorithm or the representation itself. We present InfoTaxa, an information-calibrated diagnostic that combines image-only clustering performance, clustering efficiency relative to held-out probe-readable information, and predictive gain from a paired auxiliary modality. Clustering efficiency assesses the taxonomic information retained by the partition, while auxiliary gain measures additional predictive value beyond the tested image representation. On BIOSCAN-5M, a reference pipeline of BioCLIP~2, UMAP and HDBSCAN achieves adjusted mutual information (AMI) of $0.79$ at family but only $0.50$ at species. Its clustering efficiency decreases from $0.91$ at order to $0.53$ at species, while paired DNA reduces held-out species-level cross-entropy by $1.99$ bits. The DNA gain persists across encoder controls and barcode-grouped folds but decreases for better-sampled species. BioCLIP~2's pretraining exposure to the evaluation specimens limits generalisation claims; however, DINOv3, without explicit BIOSCAN taxonomic supervision, exhibits a similar pattern ($2.94$-bit DNA gain). On CUB-200-2011, image-derived attributes provide no measurable additional gain for six foundation-model encoders, but add 0.39 bits for ResNet-18. Practical evaluations show that probe estimates support encoder comparison, but the diagnostic offers no clear advantage over simpler criteria across the three tested applications. These findings indicate that species-level clustering on BIOSCAN-5M is both clustering-limited and representation-limited under the evaluated protocol, motivating improvements to clustering methods and visual representations.
