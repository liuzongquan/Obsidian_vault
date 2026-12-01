---
title: "Understanding Multimodal Social Interaction Beyond the Image Plane"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 81
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.39981"
tags: ["MMSI4D", "4D社交推理", "3D关系"]
---

# Understanding Multimodal Social Interaction Beyond the Image Plane

提出MMSI4D，显式编码说话者4D运动与3D人际关系，在MMSI基准上显著优于2D方法。

[阅读原文](https://arxiv.org/abs/2611.39981)

## 内容

arXiv:2611.39981v1 Announce Type: new
Abstract: Understanding social interactions requires interpreting not only what people say but also how they behave toward one another. Particularly in multi-party conversations, this becomes highly complex, requiring a holistic understanding of the speaker's spatial and social relationships with surrounding participants. However, conventional approaches relying on 2D representations often struggle to interpret the speaker's nonverbal cues, such as gaze and gestures, which are directional and thus depend on the participants' spatial arrangement. We therefore introduce MMSI4D, the first social referent reasoning approach that explicitly encodes the speaker's 4D motion and 3D relationships with each participant. Leveraging off-the-shelf human mesh recovery, our model represents each of these relationships as a distinct token, allowing it to connect the speaker's cues to each candidate. On two social referent reasoning tasks of the MMSI benchmark, MMSI4D more than doubles the gain of the prior 2D keypoint-based approach over language-only models and outperforms recent zero-shot video large multimodal models. Controlled comparisons demonstrate that 3D representations consistently improve accuracy over their 2D projections across architectures, underscoring the value of reasoning explicitly in 3D. Our analysis further shows that the benefit of 3D grows as participants appearing close in the image lie at increasingly different distances from the camera, highlighting the 3D arrangement as key to resolving the ambiguities inherent in multi-party interactions.
