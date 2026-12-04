---
title: "In4Graph: Incremental Global-Temporal 4D Scene Graph Generation for Dynamic Human Environments"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 71
published: "2026-12-04T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.04994"
tags: ["4D场景图", "人物事件", "Virtual4DSG"]
---

# In4Graph: Incremental Global-Temporal 4D Scene Graph Generation for Dynamic Human Environments

In4Graph双分支增量生成全局-时序4D场景图，Virtual4DSG上全局R@100提升4.9点、时序R@10提升17.3点。

[阅读原文](https://arxiv.org/abs/2612.04994)

## 内容

arXiv:2612.04994v1 Announce Type: new
Abstract: Scene graphs provide embodied agents with a structured representation for maintaining knowledge of their surroundings. Dynamic human environments, however, require both a persistent estimate of the current scene state and human-object events with their temporal extent. Existing 3D scene graph methods typically emphasize persistent scene structure, while many 4D approaches focus on time-varying interactions; jointly modeling both remains underexplored. We formulate incremental global-temporal 4D scene graph generation, in which a system incrementally updates a persistent scene graph while recognizing sparse human-object events and estimating their temporal support from streaming 3D observations. We introduce In4Graph, a dual-branch framework that models global and temporal relations in separate semantic spaces while enabling information exchange between them. Persistent scene context supports temporal reasoning, and temporally refined object features update global node representations. We also introduce Virtual4DSG, a VirtualHome-based benchmark containing synchronized 3D observations, persistent object identities, human motion, human-object event intervals, and final-state global relation annotations. On Virtual4DSG, In4Graph improves global scan-level R@100 by 4.9 points and temporal scan-level R@10 by 17.3 points over the strongest fully comparable baselines. Ablations show that bidirectional exchange improves both tasks over no exchange.
