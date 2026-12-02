---
title: "A Vision Model for Localisation and Motion Prediction in Autonomous Guidewire Navigation"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 74
published: "2026-12-02T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.01074"
tags: ["导丝定位", "运动预测", "血管介入"]
---

# A Vision Model for Localisation and Motion Prediction in Autonomous Guidewire Navigation

提出从透视图像无标记定位导丝并预测三帧后运动的流程，ResNet-18图头定位最优，结果显示定位精度限制运动预测。

[阅读原文](https://arxiv.org/abs/2612.01074)

## 内容

arXiv:2612.01074v1 Announce Type: new
Abstract: Purpose: Autonomous endovascular navigation requires continuous, marker-free localisation of the guidewire and prediction of its next motion. We aim to estimate both from a fluoroscopy image, while establishing what a motion predictor requires from the localiser. Methods: We propose a pipeline which localises the guidewire using nodes placed at fixed distances from the tip, and forecasts their motion three frames ahead from the localised nodes and command. We evaluated the pipeline using two different datasets (constant insertion and policy-based navigation). Localisation was also evaluated on a real fluoroscopy dataset. Results: ResNet-18 with graph head was the most accurate localiser, with its advantage extending to motion predictions and outperforming DINOv3 (cosine direction: 0.750 vs. 0.615). Given the policy's command, the predictor also outperformed the kinematic rule using the same command information (cosine direction: 0.922 vs. 0.824). Evenly spread node placement localised the tip as accurately as the tip-anchored node placement, but displacement differed from true motion by 58%. Conclusion: Motion prediction was limited by the localiser's accuracy in simulation, so better localisation led to improvement. Future work should test the pipeline on real data with recorded commands. To our knowledge, this is the first evaluation of motion forecasting ground on an image-based localiser.
