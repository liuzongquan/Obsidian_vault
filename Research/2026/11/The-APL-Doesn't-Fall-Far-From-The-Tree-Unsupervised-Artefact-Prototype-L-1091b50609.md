---
title: "The APL Doesn't Fall Far From The Tree: Unsupervised Artefact Prototype Learning in Histopathology"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 77
published: "2026-11-09T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.08838"
tags: ["APL", "病理伪影", "无监督检测"]
---

# The APL Doesn't Fall Far From The Tree: Unsupervised Artefact Prototype Learning in Histopathology

APL利用冻结病理基础模型嵌入空间的分布外原型，无监督检测全切片伪影，优于GrandQC与HistoART。

[阅读原文](https://arxiv.org/abs/2611.08838)

## 内容

arXiv:2611.08838v1 Announce Type: new
Abstract: Histopathology foundation models provide rich representations of tissue morphology, but technical artefacts in whole slide images introduce noise that may impact diagnostic accuracy. We introduce Artefact Prototype Learning (APL), a novel approach to detecting these artefacts that exploits the geometry of pre-trained embedding spaces without manual labels or fine-tuning. Rather than treating artefacts as isolated outliers, APL computes prototypes of out-of-distribution patches and uses them to distinguish artefact-associated patterns from tissue. Evaluation on a single-centre dataset shows that APL outperforms prior methods GrandQC and HistoART in detecting artefacts such as blur, dark spots, slide edges and pen marks, but struggles with tissue folds and blood. These results show that frozen pre-trained embeddings already carry information that allows artefact detection without expensive labels or vast computational resources.
