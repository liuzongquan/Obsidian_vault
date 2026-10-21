---
title: "SpecMRL: Redesign Matryoshka Representation Learning within Parametric Spectrum"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 77
published: "2026-10-21T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.26824"
tags: ["SpecMRL", "Matryoshka", "谱基"]
---

# SpecMRL: Redesign Matryoshka Representation Learning within Parametric Spectrum

提出SpecMRL，在Matryoshka表示学习中引入参数导出的谱基，MTEB上各压缩维度均优于MRL，半维即超全维MRL。

[阅读原文](https://arxiv.org/abs/2610.26824)

## 内容

arXiv:2610.26824v1 Announce Type: new
Abstract: Matryoshka Representation Learning (MRL) is designed to support flexible representation sizes by jointly optimizing nested prefixes. While effective, this design lacks an explicit constraint to ensure that the leading portion provides a suitable compact encoding. To address this, we propose SpecMRL, which reorganizes the feature space to enable more effective prefix readout. Specifically, we extend MRL with a parameter-derived spectral basis organized with feature importance. SpecMRL otherwise follows standard MRL, with prefix readout performed in the learned spectral space. Experiments on MTEB show that SpecMRL outperforms MRL at all evaluated reduced dimensions, with larger gains under more aggressive compression. These results suggest that the learned spectral basis better prioritizes informative directions, enabling more effective representation compression. Notably, SpecMRL extends the performance frontier of MRL, surpassing full-dimensional MRL with only half the embedding dimensions.
