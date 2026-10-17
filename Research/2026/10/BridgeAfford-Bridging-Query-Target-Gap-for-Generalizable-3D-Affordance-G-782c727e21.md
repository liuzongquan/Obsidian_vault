---
title: "BridgeAfford: Bridging Query-Target Gap for Generalizable 3D Affordance Grounding"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 74
published: "2026-10-17T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.21918"
tags: ["BridgeAfford", "3D可供性", "泛化"]
---

# BridgeAfford: Bridging Query-Target Gap for Generalizable 3D Affordance Grounding

提出BridgeAfford通过交互区域对齐与视觉证据聚合缩小查询-目标语义差，提升未见物体3D可供性定位。

[阅读原文](https://arxiv.org/abs/2610.21918)

## 内容

arXiv:2610.21918v1 Announce Type: cross
Abstract: Language-guided 3D affordance grounding aims to localize functional regions on 3D objects according to interaction intents. However, existing methods exhibit poor generalization to unseen objects. One challenge is the query-target gap: a semantic discrepancy between query features encoding interaction intents and target-region features, leading to inaccurate grounding. End-to-end training favors query representations tailored to seen objects, limiting their compatibility with shifted target-region features on unseen objects. To address this issue, we propose BridgeAfford, a framework that reduces the query-target semantic gap from two complementary perspectives. First, Interaction Region Alignment (IRA) promotes cross-object alignment among geometrically similar interaction regions during training. This enables structures on unseen objects that resemble previously observed ones to produce representations similar to those learned during training, facilitating target-region recognition. Second, Visual Evidence Aggregation (VEA) leverages a 2D affordance model to refine the attention distribution and guide the query toward the correct region, yielding more target-aware queries. Extensive experiments on the LASO and PIAD datasets demonstrate that BridgeAfford outperforms existing methods, particularly on unseen objects, highlighting its robust generalization ability.
