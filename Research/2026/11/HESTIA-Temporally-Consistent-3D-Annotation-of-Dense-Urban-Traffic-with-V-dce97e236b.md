---
title: "HESTIA: Temporally Consistent 3D Annotation of Dense Urban Traffic with Vision Language Verification"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 70
published: "2026-11-30T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.35146"
tags: ["HESTIA", "3D标注", "nuScenes"]
---

# HESTIA: Temporally Consistent 3D Annotation of Dense Urban Traffic with Vision Language Verification

提出HESTIA 3D标注流水线，用2D检测、LiDAR定位与VLM验证，伪标签训练得0.664 mAP。

[阅读原文](https://arxiv.org/abs/2611.35146)

## 内容

arXiv:2611.35146v1 Announce Type: new
Abstract: Hand labeling 3D boxes for dense traffic is slow, and South Asian traffic adds vehicle classes unknown to pub- lic detectors. We present HESTIA, an annotation pipeline that decides in camera images which objects exist and lets LiDAR place them. Two merged 2D detectors, a bearing gate, Segment Anything Model (SAM) tracking and a blind vision language model (VLM) verifier produce masks and tracks. A lift, a box refiner, temporal fusion and a yaw model turn them into 3D boxes. The refiner and yaw model are trained on Waymo Open labels. On the nuScenes train split the HESTIA pseudo labels reach 0.337 eight class mean average precision (mAP). VESPA trains on no label and re- ports 0.110 there, and every box of both labelers carries a confidence score of one. A CenterPoint 3D detector trained on these labels scores 0.664 class agnostic mAP, against 0.530 with VESPA labels. On nuScenes val the smoothing of temporal fusion raises tracking accuracy AMOTA from 0.340 to 0.365. The second 2D detector is a YOLO11x fine tuned on South Asian road datasets and adds cycle rickshaws and auto rickshaws. The VLM verifier is fine tuned on driving and South Asian datasets. We release DHAKA200 with our 3D boxes and instance masks. It holds two hundred Dhaka scenes in nuScenes format. Every city that a self-driving or driver-assist system enters brings its own traffic mix and vehicle types. An automatic 3D labeler lets a team build training data for that city without months of hand labeling.
