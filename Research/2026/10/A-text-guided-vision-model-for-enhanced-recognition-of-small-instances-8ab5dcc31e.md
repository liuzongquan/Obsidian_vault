---
title: "A text-guided vision model for enhanced recognition of small instances"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 73
published: "2026-10-14T12:00:00+08:00"
link: "https://arxiv.org/abs/2602.19503"
tags: ["YOLO-World", "文本引导检测", "无人机"]
---

# A text-guided vision model for enhanced recognition of small instances

改进YOLO-World检测小目标，VisDrone上mAP@0.5提升至30.7%。

[阅读原文](https://arxiv.org/abs/2602.19503)

## 内容

arXiv:2602.19503v2 Announce Type: replace
Abstract: As drone-based object detection technology continues to evolve, the demand is shifting from merely detecting objects to enabling users to accurately identify specific targets. For example, users can input particular targets as prompts to precisely detect desired objects. To address this need, an efficient text-guided object detection model has been developed to enhance the detection of small objects. Specifically, an improved version of the existing YOLO-World model is introduced. The proposed method replaces the C2f layer in the YOLOv8 backbone with a C3k2 layer, enabling more precise representation of local features, particularly for small objects or those with clearly defined boundaries. Additionally, the proposed architecture improves processing speed and efficiency through parallel processing optimization, while also contributing to a more lightweight model design. Comparative experiments on the VisDrone dataset show that the proposed model outperforms the original YOLO-World model, with precision increasing from 40.6% to 41.6%, recall from 30.8% to 31%, F1 score from 35% to 35.5%, and mAP@0.5 from 30.4% to 30.7%, confirming its enhanced accuracy. Furthermore, the model demonstrates superior lightweight performance, with the parameter count reduced from 4 million to 3.8 million and FLOPs decreasing from 15.7 billion to 15.2 billion. These results indicate that the proposed approach provides a practical and effective solution for precise object detection in drone-based applications.
