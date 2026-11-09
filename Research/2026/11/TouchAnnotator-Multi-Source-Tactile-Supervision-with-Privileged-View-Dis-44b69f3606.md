---
title: "TouchAnnotator: Multi-Source Tactile Supervision with Privileged-View Distillation"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 77
published: "2026-11-09T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.09129"
tags: ["触觉标注", "特权视角蒸馏", "第一视角视频"]
---

# TouchAnnotator: Multi-Source Tactile Supervision with Privileged-View Distillation

用多源触觉监督与特权视角蒸馏，从第一视角视频标注手部接触与压力，时序精度提升5.38点。

[阅读原文](https://arxiv.org/abs/2611.09129)

## 内容

arXiv:2611.09129v1 Announce Type: new
Abstract: Egocentric video captures human-object interaction at scale but rarely includes tactile labels for hidden contact and pressure. We introduce TouchAnnotator, an ego-only bimanual tactile annotator trained with multi-source tactile supervision and privileged-view distillation. A canonical hand field unifies glove pressure, geometry-derived human contact, and robot fingertip deformation from six datasets and three embodiments, while source-aware masks preserve valid targets. During training, an EMA teacher observes synchronized ego and wrist views and distills hand-local representations and tactile predictions into a student that uses only ego video and estimated pose at inference. Compact past-clip memory supplies temporal context. We evaluate on EgoTouch, zero-shot FPHA transfer, and 860 synchronized glove recordings. The model transfers to bare-hand contact and produces qualitatively coherent tactile responses across bare-hand, gloved-hand, and robot embodiments. On measured recordings, it improves temporal accuracy by 5.38 points and Volumetric IoU by 5.02 points under a shared protocol. These results show that heterogeneous human--robot supervision and privileged training views can turn egocentric video into dense tactile annotations.
