---
title: "RoleWorld: Knowledge Transfer in World Modeling with Functional Role Abstractions"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 79
published: "2026-10-12T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.13172"
tags: ["RoleWorld", "世界模型", "角色抽象"]
---

# RoleWorld: Knowledge Transfer in World Modeling with Functional Role Abstractions

提出符号世界建模方法RoleWorld，用可复用角色原型与参数值抽象物体交互行为，在MARS基准上实现对物体行为显著改变环境的稳健泛化。

[阅读原文](https://arxiv.org/abs/2610.13172)

## 内容

arXiv:2610.13172v1 Announce Type: new
Abstract: World models enable large language model (LLM) agents to anticipate action effects and make informed decisions. For generalization, it is desirable for such world models to transfer efficiently to new environments with similar interaction structure and underlying dynamics. Recent approaches encode world dynamics as symbolic rules or executable programs, whose compositional structure in principle affords transfer, but still organize such knowledge around environment-specific objects. To address this limitation, we introduce RoleWorld, a symbolic world modeling approach which uses reusable prototypes and environment-specific parameter values as functional role abstractions to represent how objects behave in interactions. From interaction trajectories, a teacher LLM extracts role prototypes and executable transition rules defined over role instances, together with a skill that guides the actor LLM to use role information in decision making. In a target world, without the teacher, the actor uses this skill together with its current role assignments and parameter estimates, and actively tests a role instance hypothesis through interaction when its uncertainty affects the current decision. Feedback from each action refines role assignments and estimates parameter values online, with no LLM parameter updates and the transition rules held fixed. Experiments on MARS benchmark show that RoleWorld enables robust generalization across environments with significantly altered object behavior, suggesting that functional role abstractions can serve as an effective component for knowledge transfer in world modeling. Project Page: https://future-item.github.io/RoleWorld.
