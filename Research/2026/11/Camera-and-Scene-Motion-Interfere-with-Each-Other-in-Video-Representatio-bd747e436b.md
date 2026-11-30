---
title: "Camera and Scene Motion Interfere with Each Other in Video Representations"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 81
published: "2026-11-30T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.36350"
tags: ["Freeze基准", "相机运动", "场景运动"]
---

# Camera and Scene Motion Interfere with Each Other in Video Representations

提出Freeze基准测量视频表示中相机与场景运动相互干扰，并用CamBit和SceneBit后处理映射缓解。

[阅读原文](https://arxiv.org/abs/2611.36350)

## 内容

arXiv:2611.36350v1 Announce Type: new
Abstract: Real-world videos often contain both camera motion and scene motion, which are typically encoded jointly within video representations. This joint encoding raises the possibility that the two sources of motion may interfere with one another, potentially affecting the quality of the learned representations. In this paper, we first investigate whether and to what extent camera motion and scene motion adversely affect the performance of state-of-the-art video foundation models on downstream tasks. To this end, we introduce Freeze, a synthetic benchmark composed of triplets of video clips: one where both objects and camera are moving, the same with fixed camera, and the same with fixed scene. To our knowledge, it is the first benchmark that makes the interference of camera motion and scene motion measurable under controlled conditions. We test four video foundation models on Freeze and find that all of them perform better on every camera and scene task once the other motion is frozen, so the motion interference exists in both directions. Given this observation, our second focus is to explore whether the representations of the frozen versions can be approximated simply, in a post hoc manner. We leverage Freeze to learn two lightweight mappings that take as input video features and bring them closer to the frozen-scene and frozen-camera versions, respectively. The resulting camera representation, CamBit, improves camera understanding and geometric grounding on real videos for nearly every task and backbone. The scene representation, SceneBit, improves the scene tasks of Freeze and those on real videos, and our analysis shows that its effect is highly context-dependent. Overall, Freeze and the post hoc mappings open a new path towards understanding how camera and scene motion interact in video representation learning, and mitigating their interference where it arises.
