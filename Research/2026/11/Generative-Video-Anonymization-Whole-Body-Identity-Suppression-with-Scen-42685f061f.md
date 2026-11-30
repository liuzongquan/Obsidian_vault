---
title: "Generative Video Anonymization: Whole-Body Identity Suppression with Scene and Action Preservation"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 83
published: "2026-11-30T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.37582"
tags: ["MOSAIC", "视频匿名化", "身份抑制"]
---

# Generative Video Anonymization: Whole-Body Identity Suppression with Scene and Action Preservation

提出生成式视频匿名化任务与MOSAIC免训练管线，抑制全身身份并保持场景动作。

[阅读原文](https://arxiv.org/abs/2611.37582)

## 内容

arXiv:2611.37582v1 Announce Type: new
Abstract: Re-identification systems recognize people by body shape, clothing, hair and gait, so anonymizing only the face leaves most of a person's identity in a video. We study Generative Video Anonymization (GVA): replacing every person in a video with a different person who performs the same action in the same scene. We formalize GVA as identity suppression under action, scene and temporal constraints, and argue that general video editing methods are ill-suited to it because they do not ground the subject, do not push the identity away, and do not anchor the new identity over time. We propose an evaluation protocol that attacks anonymized videos with temporally disjoint retrieval and with appearance, clothes-changing, face, gait and soft-biometric attackers, and that measures utility on time-aligned frames. We introduce Belvedere Museum, an egocentric benchmark recorded during regular museum visits, where visitors must be distinguished from painted and sculpted people. Finally, we present MOSAIC, a training-free pipeline that grounds people with LMM-verified segmentation, plans a counterfactual identity per clip, and regenerates the people with a mask-conditioned video diffusion transformer. On OpenHumanVid, where the original video is re-identified at 95% cross-time Rank-1, MOSAIC reduces appearance, clothes-changing, face and gait attackers to 24.5, 19.5, 4.9 and 42.6, the lowest of any temporally coherent generative method, while preserving the scene at 0.951 SPS.
