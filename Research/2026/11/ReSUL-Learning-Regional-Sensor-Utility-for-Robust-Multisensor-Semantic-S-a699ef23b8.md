---
title: "ReSUL: Learning Regional Sensor Utility for Robust Multisensor Semantic Segmentation"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 80
published: "2026-11-24T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.28084"
tags: ["ReSUL", "多传感器分割", "区域效用"]
---

# ReSUL: Learning Regional Sensor Utility for Robust Multisensor Semantic Segmentation

学习传感器区域对分割风险的效用并路由融合，严重热位移下mIoU领先7.19点。

[阅读原文](https://arxiv.org/abs/2611.28084)

## 内容

arXiv:2611.28084v1 Announce Type: new
Abstract: A corrupted sensor observation is not necessarily useless: misalignment can place informative scene structure at the wrong location. Robust multisensor segmentation must determine where to retain this evidence, where to exclude it, and where repair can recover its value. We introduce Regional Sensor Utility Learning (ReSUL), which learns these choices through their effect on segmentation risk. ReSUL compares full-sensor predictions, sensor-exclusion paths, and a re-registration path for displaced thermal inputs. A router predicts each path's signed reduction in category-balanced Brier risk relative to a fixed reference, then uses these estimates to allocate spatial mixture weights. This supervision connects spatial allocation to measurable task benefit without requiring fault labels at inference. MFNet experiments compare project-trained models under eleven clean and disturbed input conditions. ReSUL ranks first in 10 of 11 conditions in both ImageNet-1k and ImageNet-22k comparisons. Under severe thermal displacement, it reaches 54.58% and 55.63% mIoU, exceeding the strongest competing method in each group by 7.19 and 5.63 percentage points. Fixed-bank MFNet ablations show that utility supervision improves all eleven condition means over task-only routing. These results support learning how to use disturbed observations through their regional prediction benefit. Code is available at https://github.com/D-ST-Sword/ReSUL.
