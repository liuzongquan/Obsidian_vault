---
title: "Field-Level Crop Classification via Similarity-Induced Supervision from Imperfect Labels"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 74
published: "2026-11-24T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.30515"
tags: ["SAR作物分类", "弱标签", "田块分割"]
---

# Field-Level Crop Classification via Similarity-Induced Supervision from Imperfect Labels

提出用不完美公共土地覆盖产品训练SAR作物分类，通过聚类组监督和田块投票提升少数作物精度。

[阅读原文](https://arxiv.org/abs/2611.30515)

## 内容

arXiv:2611.30515v1 Announce Type: new
Abstract: Regional-scale crop mapping is critical for food production monitoring, yet remains challenging in tropical regions, where persistent cloud cover limits optical imagery. Synthetic aperture radar (SAR) enables continuous observation throughout the agricultural cycle, but a second obstacle is label quality: national-scale land cover products exhibit systematic biases that underestimate less prevalent crops, and training directly on them inherits and amplifies their errors. This work proposes a methodology to build large-scale crop classification models from imperfect public land cover products, requiring no new field campaign, ground survey, or manual label correction. The approach combines two mechanisms. The first reduces the semantic inconsistency of the labels by shifting supervision from the sample level to the group level: a similarity-based clustering model organizes SAR time series into coherent groups, and noisy labels are used only to assign each group its most representative class. The resulting clusters are highly pure with respect to the reference classes (89.0% and 91.2% in the two study regions). The second reduces the spatial inconsistency of the predictions: a segmentation model delineates crop field boundaries from optical imagery, and patch-level predictions are consolidated by majority voting within each field, yielding spatially coherent maps. Evaluated in two Brazilian municipalities, Campo Verde (Mato Grosso) and Lu\'is Eduardo Magalh\~aes (Bahia), the approach consistently outperforms the noisy baseline in mean class accuracy, with gains of up to 10.14 percentage points, especially for minority crops. A state-scale analysis across Mato Grosso and Bahia shows stable behavior without further model adjustment, and the derived municipal crop areas are consistent with official IBGE/PAM statistics, an independent estimate the model never observes.
