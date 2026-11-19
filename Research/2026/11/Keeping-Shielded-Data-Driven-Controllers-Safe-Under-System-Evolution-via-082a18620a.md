---
title: "Keeping Shielded Data-Driven Controllers Safe Under System Evolution via Model Consistency"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 70
published: "2026-11-19T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.24428"
tags: ["安全屏障", "数据驱动控制器", "模型一致性"]
---

# Keeping Shielded Data-Driven Controllers Safe Under System Evolution via Model Consistency

提出模型驱动方法，把控制器与安全盾纳入统一模型并用一致性检查在系统演化时自动恢复安全保证，在独轮车reach-avoid任务验证。

[阅读原文](https://arxiv.org/abs/2611.24428)

## 内容

arXiv:2611.24428v1 Announce Type: cross
Abstract: Cyber-physical systems (CPS) increasingly contain data-driven controllers, which raise safety concerns given their black-box nature. A common mitigation is to enforce system safety via a shield around the controller, which restricts the inputs based on assumptions about the physical system. However, these assumptions are usually fixed and may become invalid as the system evolves (during development or due to component degradation), possibly leading to unsafe behavior. We address this limitation in a model-driven approach that treats both the data-driven controller and safety shield as first-class models that are integrated into a virtual single underlying model (V-SUM) alongside system models. We describe system evolution as changes in the associated models, such that consistency checking yields a continuous assessment of safety guarantees. In case of inconsistencies, consistency-preservation rules automatically update the models and restore a valid safety shield. We evaluate our approach on a reach-avoid task for a unicycle system. The results show that consistency-driven evolution effectively maintains safety guarantees under system changes and provides a principled basis for evaluating and restoring performance.
