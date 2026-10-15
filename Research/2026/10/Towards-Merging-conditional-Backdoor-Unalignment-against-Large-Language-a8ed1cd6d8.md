---
title: "Towards Merging-conditional Backdoor Unalignment against Large Language Models"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 78
published: "2026-10-15T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.14701"
tags: ["SMOKE", "模型合并后门", "安全失对齐"]
---

# Towards Merging-conditional Backdoor Unalignment against Large Language Models

提出单边合并条件后门OMCB威胁及SMOKE元学习攻击框架，用双层优化植入恶意后门，使其在单个模型内休眠不可检测、合并后触发安全失对齐，且对现有后门检测有抵抗力。

[阅读原文](https://arxiv.org/abs/2610.14701)

## 内容

arXiv:2610.14701v1 Announce Type: cross
Abstract: Model merging has become widely adopted for enhancing the task-specific performance of Large Language Models (LLMs) without additional training. While the specialized model from third-party platforms may undergo safety audits (e.g., backdoor detection), we reveal a novel and critical threat: One-sided Merging-Conditional Backdoor (OMCB). OMCB remains dormant and undetectable within one standalone model but activates upon merging, triggering safety unalignment. We first theoretically analyze the existence and geometric location of OMCB, revealing that the parameter shift crossing safety decision boundaries is the main cause of backdoor activation. Building upon this insight, we propose SMOKE, a meta-learning-based attack framework. SMOKE implants OMCB via a bi-level optimization strategy: the inner loop synthesizes surrogate meta-vectors through random low-rank initialization and finite-step maximization, while the outer loop optimizes the target model by simulating the merging process. Furthermore, preliminary analysis shows that the injected OMCB has bounded generalization loss under unknown merging configurations. Extensive experiments across diverse model architectures and merging techniques validate the effectiveness of SMOKE and its resistance to existing backdoor detections, highlighting a significant yet previously overlooked vulnerability in the model merging paradigm.
