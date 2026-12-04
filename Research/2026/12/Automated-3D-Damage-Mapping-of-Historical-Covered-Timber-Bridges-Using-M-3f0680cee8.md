---
title: "Automated 3D Damage Mapping of Historical Covered Timber Bridges Using Multi-View UAV Imagery"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 66
published: "2026-12-04T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.04619"
tags: ["木桥巡检", "SegFormer", "裂缝量化"]
---

# Automated 3D Damage Mapping of Historical Covered Timber Bridges Using Multi-View UAV Imagery

结合UAV影像、语义分割与摄影测量三维重建实现木结构廊桥损伤自动检测，裂缝长度误差5.8%。

[阅读原文](https://arxiv.org/abs/2612.04619)

## 内容

arXiv:2612.04619v1 Announce Type: new
Abstract: Historical covered timber bridges require periodic inspection to assess their condition and identify visible damage that may indicate maintenance needs. The conventional visual inspection is labor intensive, subjective and constrained by the limitation of translating image observations into accurate structural damage information (e.g. crack lengths, locations). This study proposes a novel methodology for detection, mapping and quantification of structural damages on covered timber bridges. The proposed methodology integrates unmanned aerial vehicle (UAV) image acquisition, semantic segmentation, photogrammetric 3D reconstruction, and component-level damage quantification. Three deep-learning-based semantic segmentation architectures, U-Net and DeepLabv3+ (convolutional neural networks) and SegFormer (a transformer-based network), were adopted and evaluated for pixel-level identification of multiple visible damage classes across different covered timber bridges. SegFormer was found to provide the optimal results in terms of mean intersection-over-union and Dice score equal to 0.693 and 0.819 correspondingly. Separately from the semantic-segmentation evaluation, a reference set of 45 visible defects was used to assess 3D damage localization, component assignment, and geometric quantification. The resulting mean absolute percentage error was 5.8% for measuring crack length and 7.1% for identifying affected surface area, while in total 95.6% of the evaluated defects were assigned to the correct bridge component. Through providing the damage type, spatial location, associated bridge component, crack length, affected surface area, and source-image confidence, the proposed framework supports objective and spatially organized inspection documentation.
