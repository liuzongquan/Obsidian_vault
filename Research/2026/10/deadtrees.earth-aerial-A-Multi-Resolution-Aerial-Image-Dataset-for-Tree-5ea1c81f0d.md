---
title: "deadtrees.earth-aerial: A Multi-Resolution Aerial Image Dataset for Tree Cover and Mortality Detection"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 78
published: "2026-10-14T12:00:00+08:00"
link: "https://arxiv.org/abs/2605.19605"
tags: ["树冠分割", "遥感数据集", "树木死亡"]
---

# deadtrees.earth-aerial: A Multi-Resolution Aerial Image Dataset for Tree Cover and Mortality Detection

发布多分辨率航空影像数据集deadtrees.earth-aerial，用于树冠覆盖与死亡检测。

[阅读原文](https://arxiv.org/abs/2605.19605)

## 内容

arXiv:2605.19605v2 Announce Type: replace
Abstract: Forests worldwide are increasingly threatened by climate change and disturbances such as fire, pests, and pathogens, creating a need for scalable monitoring of tree cover and tree mortality. Aerial imagery from drones and aircraft enables detailed mapping of tree crowns and mortality, but progress is limited by the lack of globally distributed, multi-biome, harmonized datasets for joint segmentation of tree cover and mortality. To address this, we introduce two open, machine-learning-ready datasets for joint segmentation of tree cover and tree mortality from centimeter-scale aerial imagery across globally distributed sites. Our training dataset, DTE-aerial-train, comprises 346K image patches of $1024 \times 1024$ pixels at spatial resolutions from 2.5 to 20\,cm, with audited pseudo-labels for tree cover and mortality and expert annotations for rare mortality sites. Our evaluation dataset, DTE-aerial-bench, is a multi-biome, multi-resolution benchmark of 25 globally distributed orthoimages (525 patches) with expert annotations for both tree cover and mortality. Both datasets span tropical, temperate, boreal, and dryland biomes and cover a wide range of forest structures and mortality patterns. Using the benchmark, we establish reference baselines for mortality and tree cover segmentation across biomes and spatial resolutions. Improvements over prior models vary by biome: they are largest in boreal and montane forests (F1 from 0.40 to 0.58) and smaller in tropical forests and drylands. For data, model and code, please visit our \href{https://ayushi-3536.github.io/deadtrees\_aerial.github.io/}{project page}. An interactive visualization of the benchmark dataset is also available at \href{https://deadtrees.earth/releases/dte-aerial-bench}{our release page}.
