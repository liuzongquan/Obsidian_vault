---
title: "Duet-PRM: Factorizing Plan Reliability and Step Correctness in Process Reward Models"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 82
published: "2026-12-02T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.02167"
tags: ["Duet-PRM", "过程奖励模型", "计划可靠性"]
---

# Duet-PRM: Factorizing Plan Reliability and Step Correctness in Process Reward Models

提出Duet-PRM分离计划可靠性与步骤正确性，用多次独立执行自动构造监督；Best-of-8平均准确率63.4%，缩小14.0%的oracle差距。

[阅读原文](https://arxiv.org/abs/2612.02167)

## 内容

arXiv:2612.02167v1 Announce Type: new
Abstract: Process reward models (PRMs) provide fine-grained supervision for multi-step reasoning, but most existing approaches collapse different sources of reasoning failure into a single step-level reward. We identify this issue as plan-step conflation: an incorrect trajectory may arise either from an unreliable plan or from incorrect execution of an otherwise reasonable plan. To address this, we propose Duet-PRM, a generative PRM that separately predicts plan-level reliability and step-level correctness. We construct the required factorized supervision through a fully automated pipeline based on multiple independent executions, without human annotation or auxiliary LLMs. Across four mathematical reasoning benchmarks, the two reward signals provide complementary information, and their combination consistently improves chain discrimination and Best-of-N selection over either component alone. Duet-PRM achieves the highest average Best-of-8 accuracy of 63.4% among the evaluated PRMs, closing 14.0% of the remaining gap between majority voting and oracle accuracy, nearly twice the 7.4% achieved by the strongest competing PRM. Further analysis links higher predicted plan scores to higher reasoning success rates and shows that plan-level evidence can correct selection errors. Beyond post-hoc selection, we further use the two scores to guide replanning and local step repair during generation, improving final-answer accuracy on trajectories with accepted interventions.
