---
title: "La-Ribo: RNA Co-Design via Geometry-Latent Flow Matching"
source: "arXiv Papers(cs.AI)"
category: "学术研究"
score: 84
published: "2026-10-10T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.12236"
tags: ["La-Ribo", "RNA设计", "流匹配"]
---

# La-Ribo: RNA Co-Design via Geometry-Latent Flow Matching

提出La-Ribo，通过几何-潜空间流匹配联合设计RNA序列与结构，提升可设计性。

[阅读原文](https://arxiv.org/abs/2610.12236)

## 内容

arXiv:2610.12236v1 Announce Type: cross
Abstract: RNA function arises from the coupling of nucleotide sequence and three-dimensional structure, motivating their joint design. Coordinating global folding with nucleotide-level detail remains challenging under limited structural supervision. We introduce La-Ribo, a generative framework for RNA sequence-structure co-design via geometry-latent flow matching. La-Ribo retains a sparse phosphate-sugar--base scaffold and encodes nucleotide identity and local conformation in residue-wise latents. A shared flow network generates both jointly, and an RNA-specific decoder then reconstructs all heavy atoms. To expand supervision, we construct a quality-controlled corpus of 168,561 RNA structures, integrating experimental data with predictions from three folding models, including 10,631 MSA-supported structures generated in this work. La-Ribo improves designability and codesignability over the evaluated baselines across sampling budgets and two refolding models, and the same prior supports scaffold-conditioned inverse folding without additional training.
