---
title: "BioHuman: Learning Biomechanical Human Representations from Video"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 80
published: "2026-12-04T13:00:00+08:00"
link: "https://arxiv.org/abs/2605.14772"
tags: ["BioHuman", "肌肉激活估计", "生物力学"]
---

# BioHuman: Learning Biomechanical Human Representations from Video

构建BioHuman7M大规模视觉-生物力学配对数据集并提出端到端视频到肌肉框架BioHuman，预测112维肌肉激活，在仿真基准与sEMG测量上表现良好。

[阅读原文](https://arxiv.org/abs/2605.14772)

## 内容

arXiv:2605.14772v2 Announce Type: replace
Abstract: Muscle activations provide insights into the muscular mechanisms underlying human movement, yet traditional motion analysis remains focused on body geometry and kinematics. Existing muscle activation estimation methods rely on intermediate motion representations that limit access to visual cues at the image-level. This challenge is further compounded by the lack of large-scale datasets pairing visual observations with muscle activation. To bridge vision and biomechanics, we develop BioSim to generate musculoskeletal annotations from SMPL motion and construct BioHuman7M, a 7.46-million-frame dataset with aligned visual and biomechanical information. Building on this dataset, we propose BioHuman, an end-to-end video-to-muscle framework that jointly integrates kinematic representations, image-level visual evidence, and contact context to predict full-body muscle activations. A temporal transformer processes the corresponding pose, visual, and contact tokens to directly estimate 112-dimensional muscle activations. Experiments demonstrate state-of-the-art performance on simulation-based benchmarks and strong agreement with measured surface electromyography (sEMG) signals from rehabilitation and clinical datasets. These results highlight the potential of the proposed method for gait rehabilitation and functional movement assessment.
