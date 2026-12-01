---
title: "Zero-shot Instance-decomposed 3D Gaussian Splatting using a Parametric Body Model for Pedestrians"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 76
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.38675"
tags: ["IDSplat2", "行人重建", "3DGS"]
---

# Zero-shot Instance-decomposed 3D Gaussian Splatting using a Parametric Body Model for Pedestrians

零样本重建实例分解动态驾驶场景，用参数化人体模型锚定行人高斯并支持反事实重摆姿。

[阅读原文](https://arxiv.org/abs/2611.38675)

## 内容

arXiv:2611.38675v1 Announce Type: new
Abstract: The ability to realistically simulate pedestrians in diverse driving scenarios is key to evaluating the reliability of autonomous driving systems at scale. While recent advances in 3D Gaussian Splatting (3DGS) have enabled high-fidelity reconstruction of driving scenes, accurately representing pedestrians remains challenging. Existing annotation-free reconstruction methods lack explicit, posable pedestrian representations, and methods that do model pedestrians using parametric bodies rely on precise annotated 3D trajectories. Building on IDSplat, we present IDSplat2, a zero-shot 3DGS framework for reconstructing instance-decomposed dynamic driving scenes with temporally consistent, posable pedestrian representations. For each detected pedestrian, we leverage SAM-3D-Body to extract per-frame initial body poses and initialize its Gaussians in the body model frame, ensuring they move naturally with body articulation. Through scene optimization, our framework jointly refines pedestrian body shapes, dynamic poses, and overall scene appearance. With this representation, we can repose pedestrians independently of their global trajectories and generate realistic counterfactual scenarios. In addition, we propose a lightweight, learnable pose interpolant to recover smooth and natural pedestrian poses at unobserved timestamps. Experiments on several automotive datasets show better reconstruction and novel view synthesis, particularly for pedestrians, than annotation-free baselines and even some methods using ground-truth 3D boxes. Code will be released.
