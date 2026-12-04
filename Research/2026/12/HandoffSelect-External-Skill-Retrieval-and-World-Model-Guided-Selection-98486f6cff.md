---
title: "HandoffSelect: External Skill Retrieval and World-Model-Guided Selection for Robotic Manipulation"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 76
published: "2026-12-04T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.05107"
tags: ["HandoffSelect", "技能检索", "世界模型"]
---

# HandoffSelect: External Skill Retrieval and World-Model-Guided Selection for Robotic Manipulation

提出HandoffSelect，由外层智能体检索外部技能、内层用世界模型生成动作预览择优，在RoboDojo十种布局上平均60.5分。

[阅读原文](https://arxiv.org/abs/2612.05107)

## 内容

arXiv:2612.05107v1 Announce Type: cross
Abstract: When a robot agent reviews its execution history, it may find that its existing skills cannot meet a task requirement. It can import established skills from the web to fill the gap. As the library grows, however, several skills may serve the same purpose, leaving the agent to decide which one suits the scene. We introduce HandoffSelect to address this choice. An outer agent retrieves, adapts, and tests external skills when it identifies a capability gap. An inner agent reads descriptions of competing skills from memory and uses an action-conditioned world model to generate video previews of their proposed actions. It compares the states these actions would leave for the next skill. In egg placement, for example, the arm can grasp the egg securely and still strike the holder lid as it moves. The agent can inspect the previews for this risk before selecting a skill. With online world-model selection, HandoffSelect averaged 60.5 points across ten simulated RoboDojo egg-holder layouts. In a separate evaluation, specializing a RoboJEPA-based prediction head for lid contact increased the number of windows with warnings before lid motion from 15/20 to 18/20. Average precision rose from 0.141 to 0.188, while the background false-alarm rate rose from 24.5% to 28.8%.
