---
title: "Data Amount Heterogeneity Improves Performance in Federated Learning for Neuroimaging"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 78
published: "2026-10-30T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.38172"
tags: ["联邦学习", "神经影像", "数据异质性"]
---

# Data Amount Heterogeneity Improves Performance in Federated Learning for Neuroimaging

研究发现数据量异构的联邦比同构联邦表现更好，大站点可加速收敛并接近集中训练。

[阅读原文](https://arxiv.org/abs/2610.38172)

## 内容

arXiv:2610.38172v1 Announce Type: cross
Abstract: Federated Learning (FL) allows for secure analysis of distributed data without data sharing. We and others have successfully applied FL to neuroimaging tasks, such as Alzheimer's disease classification from structural magnetic resonance imaging (MRI). FL trains a deep learning model locally at each site, encrypts the local model parameters and sends them to a federation controller that aggregates the local models under homomorphic encryption, the resulting community model is sent back to the sites for further training, and the process repeats for a number of rounds. FL often achieves learning performance (e.g., accuracy) close to centralized training, but no data leaves the sites and model parameters are protected through encryption and other measures.
In this paper, we show that federations composed of sites with heterogeneous amounts of data (1 large site plus small sites) perform better than homogeneous (same data per site) federations, particularly in low data regimes, while reaching performance close to centralized training. Having a big site often results in faster convergence and higher final accuracy. Heterogeneous federations better exploit sites with small amounts of data, a common situation in large consortia such as ENIGMA.
