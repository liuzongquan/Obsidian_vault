---
title: "HSI-Road Relabeled: Surface-Aware Road-Scene Segmentation"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 68
published: "2026-10-14T12:00:00+08:00"
link: "https://arxiv.org/abs/2609.12151"
tags: ["HSI-Road", "路面分割", "RGB-NIR"]
---

# HSI-Road Relabeled: Surface-Aware Road-Scene Segmentation

为HSI-Road数据集新增六类路面标注与RGB-NIR配准，比较RGB、NIR及通道堆叠分割效果。

[阅读原文](https://arxiv.org/abs/2609.12151)

## 内容

arXiv:2609.12151v3 Announce Type: replace
Abstract: The HSI-Road dataset provides paired RGB and 25-channel NIR (680-960nm) images with binary masks but no surface-level labels. This paper introduces a manually labeled six-class taxonomy: Background, Asphalt, Concrete, Dirt, Water, and Grass, and an RGB-to-NIR registration pipeline with corresponding annotations. Six semantic-segmentation models are evaluated under four input configurations: original-resolution RGB, registered low-resolution RGB (RGB$\_{\text{reg}}$), NIR, and channel-stacked RGB$\_{\text{reg}}$-NIR (RGBN$\_{\text{stk}}$). The comparison quantifies the effect of spatial-resolution reduction on RGB, along with evaluation of NIR and RGBN$\_{\text{stk}}$, with results reported using per-class and mean IoU and F1 scores. The original-resolution RGB achieves the highest overall performance but contains 12$\times$ more pixels and incurs a 15.5-20.6$\%$ latency penalty compared to the reduced-resolution inputs. At the common 192$\times$384 resolution, RGBN$\_{\text{stk}}$ outperforms NIR for all six models and RGB$\_{\text{reg}}$ for five of six, with the most consistent gains for the Water class. These results highlight the importance of spatial resolution while showing that NIR provides complementary information to RGB.
