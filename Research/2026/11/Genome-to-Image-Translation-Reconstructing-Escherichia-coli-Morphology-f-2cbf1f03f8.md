---
title: "Genome-to-Image Translation: Reconstructing Escherichia coli Morphology from Genomic Sequences"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 76
published: "2026-11-24T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.31132"
tags: ["基因组到图像", "E. coli", "WGAN"]
---

# Genome-to-Image Translation: Reconstructing Escherichia coli Morphology from Genomic Sequences

用冻结基因组语言模型编码序列，条件WGAN从基因组嵌入合成大肠杆菌菌落图像，并提升耐药分类召回。

[阅读原文](https://arxiv.org/abs/2611.31132)

## 内容

arXiv:2611.31132v1 Announce Type: new
Abstract: Antimicrobial resistance in Escherichia coli is established in routine practice by culture-based susceptibility testing, which is slow relative to the clinical need for an early treatment decision. Resistance status also leaves a measurable trace in cell morphology, and whole-genome sequencing of clinical isolates is increasingly available, which raises the question of whether colony appearance can be predicted directly from an isolate's genome. We formulate this as a conditional image-generation problem. The assembled contigs of each isolate are encoded into a single 768-dimensional vector by a frozen genomic language model through a segment-contig-isolate aggregation hierarchy, and a conditional Wasserstein GAN with gradient penalty synthesizes colony images from this embedding together with the applied antibiotic and the resistance label. We train on 167,356 single-cell images from 22 clinical blood isolates imaged under azithromycin, ciprofloxacin, tetracycline, and a no-drug control, compare seven pretrained convolutional backbones inside the generator, and select ConvNeXt-Tiny on distributional image-quality metrics. The synthetic images are then assessed extrinsically: added to a reduced real training set, they improve per-antibiotic resistance classification, with a significant gain in resistant-class recall.
