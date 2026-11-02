---
title: "The Depth Flow of Token Representations Is Nonlinear and Does Not Descend Its Own Density"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 76
published: "2026-11-02T13:00:00+08:00"
link: "https://arxiv.org/abs/2608.29706"
tags: ["表征动态", "Langevin模型", "Pythia"]
---

# The Depth Flow of Token Representations Is Nonlinear and Does Not Descend Its Own Density

将token表征的逐层演化拟合为离散Langevin流，发现漂移为非线性、不沿自身对数密度下降且旋转分量不可忽略。

[阅读原文](https://arxiv.org/abs/2608.29706)

## 内容

arXiv:2608.29706v2 Announce Type: replace
Abstract: A token's representation is carried through the network layer by layer. The whole vocabulary carried together forms a flow. We fit this flow's equation of motion as a discrete Langevin model over corpus-mean trajectories of Pythia-160M and Pythia-410M, and score the predicted steps on held-out tokens. Linear maps are often used as cheap surrogates for a layer. The flow they summarize is not linear: a quadratic drift beats the linear map at every transition of both models, and the Kramers-Moyal estimator agrees wherever its neighborhoods stay local. At full width, the step of a mean trajectory is nearly affine, 3% non-affine, while the step of an individual state is not, 17%. We then characterize the flow further. First, we show that it does not descend its own log-density, whatever the diffusion matrix. The drift instead descends a potential that is not the density. Second, the rotational component is not negligible, 4 to 45% of the explainable drift, and it is the antisymmetric part of the linear map. Finally, a token keeps its angular rank and its local-density rank across all thirteen layers, on two corpora and both models.
