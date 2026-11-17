---
title: "Beyond Clear Skies: Synthetic Seasonal and Weather Variations for Real-World Drone Detection"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 80
published: "2026-11-17T13:00:00+08:00"
link: "https://arxiv.org/abs/2608.16191"
tags: ["SDV-W", "无人机检测", "恶劣天气合成"]
---

# Beyond Clear Skies: Synthetic Seasonal and Weather Variations for Real-World Drone Detection

发布SDV-W数据集，含5.5万张多季节多天气城市图像，用于评测无人机检测器退化。

[阅读原文](https://arxiv.org/abs/2608.16191)

## 内容

arXiv:2608.16191v2 Announce Type: replace
Abstract: Reliable drone detection under real-world deployment conditions requires training data that spans the full operational design domain, including adverse weather and seasonal appearance variation. However, acquiring and annotating such data at scale remains highly resource-intensive, as adverse-weather conditions are inherently difficult to control, reproduce, and sample systematically. Existing datasets therefore typically provide only limited coverage of such conditions. Conversely, synthetic data offers a scalable alternative: environmental variation becomes controllable, while modern game-engine-based pipelines provide realistic rendering and automatic annotations. Leveraging this potential, we introduce SynDroneVision-Weather (SDV-W), a systematic extension of SynDroneVision (SDV) targeting adverse-weather and seasonal domain shifts in urban drone detection. SDV-W comprises 55,187 annotated high-resolution images of urban environments, rendered across three seasonal configurations and diverse weather conditions, including rain, snow, and fog at multiple severity levels. By preserving SDV's scene and trajectory configuration, SDV-W enables controlled, condition-specific assessment of detector degradation through paired clear/adverse frames. Evaluations across representative YOLO models and real-world datasets demonstrate that SDV-W improves detection performance by reducing both missed detections and false alarms, and is most effective as a complement to general-purpose synthetic drone-detection data. SDV-W will be publicly released upon paper acceptance.
