---
title: "DeformStruct: Deformable Structure Modeling for Point-Supervised Temporal Action Localization"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 72
published: "2026-10-26T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.32321"
tags: ["DeformStruct", "时序动作定位", "点监督"]
---

# DeformStruct: Deformable Structure Modeling for Point-Supervised Temporal Action Localization

DeformStruct以结构锚点挖掘、可变形部件对齐与关系组织建模动作实例结构，改进点监督动作定位。

[阅读原文](https://arxiv.org/abs/2610.32321)

## 内容

arXiv:2610.32321v1 Announce Type: new
Abstract: Point-supervised Temporal Action Localization (PTAL) aims to localize action instances using only a single annotated timestamp for each instance. Such sparse supervision offers limited guidance for modeling the structural organization of an action instance. Existing PTAL methods primarily infer action regions from classification responses, leaving the structural organization of multiple action-related parts within each instance insufficiently modeled. To address this problem, we propose DeformStruct, an instance-level deformable structure modeling framework for PTAL. DeformStruct progressively constructs the structure of each action instance through three stages. First, Structural Anchor Mining discovers multiple anchors from annotated points and action-responsive regions, providing structural nodes grounded in the current instance. Second, Deformable Part Alignment associates latent structural parts with these anchors through deformation-aware matching, allowing their temporal supports to adapt to instance-dependent variations. Third, Relational Structural Organization explicitly models the relative temporal relations among the aligned parts, forming a relational representation that characterizes how different action-related parts are organized together. Extensive experiments on THUMOS14, ActivityNet-v1.3, GTEA, and BEOID demonstrate consistent improvements in point-supervised temporal localization and validate the effectiveness of deformable structural modeling.
