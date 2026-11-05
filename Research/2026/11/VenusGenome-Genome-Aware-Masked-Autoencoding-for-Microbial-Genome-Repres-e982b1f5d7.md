---
title: "VenusGenome: Genome-Aware Masked Autoencoding for Microbial Genome Representation Learning"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 80
published: "2026-11-05T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.05405"
tags: ["VenusGenome", "掩码自编码", "微生物基因组"]
---

# VenusGenome: Genome-Aware Masked Autoencoding for Microbial Genome Representation Learning

提出VenusGenome基因级掩码自编码器，引入contig边界与链方向注意力，11项指标中9项最优。

[阅读原文](https://arxiv.org/abs/2611.05405)

## 内容

arXiv:2611.05405v1 Announce Type: cross
Abstract: Genomic-context models have shown that contextualizing protein embeddings can improve predictions of microbial function. We observe that a gene's protein embedding is partially predictable from the embeddings of neighboring genes in the genome, motivating high-ratio masking that requires reconstruction from sparser genomic context. Genomic modeling must also distinguish biological relationships from assembly conventions, since the ordering of separate contigs does not imply adjacency and strand labels depend on the reference orientation. We therefore introduce VenusGenome, a gene-resolution masked autoencoder that combines visible-only encoding with genome-aware attention incorporating contig boundaries, relative strand orientations, and gene positions. We pretrain this model on a curated corpus of over 1.7 million microbial genome assemblies from isolate and metagenomic sources, using frozen protein embeddings as gene-level inputs. Across genome-level phenotype prediction and gene-level tasks, the resulting frozen representations achieve the highest mean performance among the evaluated models on nine of eleven primary metrics. An exploratory gene-input perturbation analysis further links representation sensitivity to experimentally measured fitness defects. Ablations support the contribution of genome-aware attention and show the benefits of masked autoencoding over BERT-style masked modeling, with further gains from higher masking ratios.
