---
title: "UniAction: Unified Action Conditioning for World Models"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 80
published: "2026-10-26T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.32977"
tags: ["UniAction", "动作条件", "世界模型"]
---

# UniAction: Unified Action Conditioning for World Models

UniAction将异构动作统一为带语义标识与时空坐标的元素集，单一联合训练模型优于各类动作专用专家。

[阅读原文](https://arxiv.org/abs/2610.32977)

## 内容

arXiv:2610.32977v1 Announce Type: new
Abstract: Actions that condition world models are highly heterogeneous, and thus existing action-conditioned world models are typically built for individual action types, fragmenting already limited action-annotated data across separate models. We introduce UniAction, a unified action-conditioning framework that represents any action as a sparse set of action elements, each with a discrete semantic identity and a continuous spatiotemporal grounding coordinate. By mapping these coordinates directly into the pretrained video model's native positional space, UniAction allows heterogeneous actions to condition a shared world model within the same spatiotemporal structure. We further introduce cardinality-calibrated attention to address the bias from differing action representation granularities. We evaluate UniAction on four representative action forms: force, camera control, hand pose, and robot pose. UniAction outperforms conditioning alternatives in action following, and a single jointly trained model surpasses the action-specific experts, showing that heterogeneous action data benefit from unified model and joint training.
