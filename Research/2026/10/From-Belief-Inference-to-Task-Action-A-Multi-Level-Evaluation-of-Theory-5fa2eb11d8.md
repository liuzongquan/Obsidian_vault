---
title: "From Belief Inference to Task Action: A Multi-Level Evaluation of Theory of Mind on Verifiable Tasks"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 80
published: "2026-10-27T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.34759"
tags: ["心智理论", "多级评测", "Claude"]
---

# From Belief Inference to Task Action: A Multi-Level Evaluation of Theory of Mind on Verifiable Tasks

构建连接信念推断与可验证任务的多级心智理论评测，发现六个模型配置中信念恢复与信念使用能力明显分离。

[阅读原文](https://arxiv.org/abs/2610.34759)

## 内容

arXiv:2610.34759v1 Announce Type: new
Abstract: Effective collaboration requires language models to understand what others know and believe, and to act accordingly. Models that assume others share their information may omit necessary communication and undermine coordination. Many theory-of-mind (ToM) benchmarks assess mental-state inference through story questions, but correct answers do not establish that models can use these judgments in subsequent tasks. We introduce a multi-level evaluation built on existing, verifiable tasks. We extend household collaboration and calendar scheduling with asymmetric information while retaining their original constraints and validators. Independent interfaces assess world understanding, information access, beliefs, decisions, and execution. Controls supply personal evidence or correct beliefs to distinguish state recovery from state use. Across six model configurations, these abilities diverge. On matched scheduling cases, Claude recovers all agent beliefs correctly but produces subjectively optimal plans in only 67.9% of cases. In household collaboration, supplying beliefs raises Qwen-27B success from 55.0% to 75.0%, yet Qwen-4B answers every fixed supplied-belief source question correctly while completing only 20.0% of the corresponding continuation condition. These results show why ToM evaluation must connect perspective inference to independently verified decisions and task consequences.
