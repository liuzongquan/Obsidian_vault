---
title: "DuoPIC: Uncertainty-Aware Voxel-Level Digital Twins of Cerebral Perfusion with Transport PDEs in Acute Stroke"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 74
published: "2026-10-27T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.33071"
tags: ["DuoPIC", "脑灌注", "数字孪生"]
---

# DuoPIC: Uncertainty-Aware Voxel-Level Digital Twins of Cerebral Perfusion with Transport PDEs in Acute Stroke

DuoPIC以Windkessel血流模型驱动示踪剂输运PDE构建无需参考图的脑灌注数字孪生，在ISLES'17与ISLES'24病灶检测AUC达0.745与0.743。

[阅读原文](https://arxiv.org/abs/2610.33071)

## 内容

arXiv:2610.33071v1 Announce Type: new
Abstract: Digital twins of cerebral perfusion relate tracer dynamics to cerebral blood flow (CBF), blood volume (CBV) and mean transit time (MTT), but must be data-driven, physically consistent and uncertainty-aware. We introduce DuoPIC, a digital twin that needs no reference maps, in which a Windkessel flow model drives a tracer transport partial differential equation (PDE). A population-level neural closure divides each region into fast and slow pathways with tracer mass and MTT conserved by construction, and a tempered posterior quantifies the uncertainty of every estimate. Its voxel maps set the state of the art for lesion detection on ISLES'17 MR (AUC 0.745) and ISLES'24 CT (0.743). On held-out patients, the neural PDE reduced the compartment's reconstruction error by 19% and lifted 95% MTT interval coverage from 88% to 94%. Code: https://github.com/detinatran/duopic
