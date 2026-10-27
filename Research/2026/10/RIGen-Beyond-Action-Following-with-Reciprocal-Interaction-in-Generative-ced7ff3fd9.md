---
title: "RIGen: Beyond Action Following with Reciprocal Interaction in Generative Gameplay"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 77
published: "2026-10-27T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.20811"
tags: ["RIGen", "生成式玩法", "FPS原型"]
---

# RIGen: Beyond Action Following with Reciprocal Interaction in Generative Gameplay

RIGen结合持久状态、可配置规则与动作条件音视频生成，构建Xonotic数据集并实现交互式生成FPS原型。

[阅读原文](https://arxiv.org/abs/2610.20811)

## 内容

arXiv:2610.20811v2 Announce Type: replace
Abstract: Generative gameplay requires more than immediate responses to player actions.Actions should have persistent consequences, while the generated world should act according to its own state and rules, shaping the player's situation and subsequent choices. Video generation captures local dynamics, but limited history, partially observed game state, and the need for contextual behavior decisions make such interactions difficult to sustain through audiovisual prediction alone. We introduce \rig (Reciprocally Interactive Generation), a framework for reciprocal interaction in generative gameplay. \rig combines persistent state and configurable rules, contextual interaction reasoning, and action-conditioned audiovisual generation. Together, these components make interaction consequences and actor behavior jointly determine generated content while maintaining consistency between game state and visible outcomes. We construct a Xonotic gameplay dataset to train an audiovisual generator for learning dynamics and interactions. Further post-training enables \rigarena, an interactive generative first-person shooter (FPS) prototype. Experiments demonstrate more reliable combat outcomes and reciprocal interaction between the player and the generated world. Project page: https://murphylmf.github.io/RIGen/.
