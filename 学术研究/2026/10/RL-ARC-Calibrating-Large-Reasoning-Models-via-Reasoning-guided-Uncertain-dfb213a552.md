---
title: "RL-ARC: Calibrating Large Reasoning Models via Reasoning-guided Uncertainty"
source: "arXiv Papers(cs.AI)"
category: "学术研究"
score: 78
published: "2026-10-10T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.11352"
tags: ["RL-ARC", "置信度校准", "推理模型"]
---

# RL-ARC: Calibrating Large Reasoning Models via Reasoning-guided Uncertainty

提出校准感知训练框架RL-ARC，联合推理置信度与答案置信度，缓解分布偏移下过度自信。

[阅读原文](https://arxiv.org/abs/2610.11352)

## 内容

arXiv:2610.11352v1 Announce Type: new
Abstract: Language models (LMs) are commonly trained with Reinforcement Learning with Verifiable Rewards (RLVR) to enhance their reasoning capabilities. However, since RLVR does not explicitly account for calibration during training, it can lead to severe calibration degradation, including overconfidence. Recent calibration-aware training methods for LMs, which incorporate objectives for uncertainty estimation into training, improve calibration but still exhibit overconfidence under distribution shift, while sacrificing reasoning performance. To this end, we propose RL-ARC, a calibration-aware training framework that jointly leverages reasoning confidence and answer confidence. Specifically, RL-ARC leverages reasoning confidence as an auxiliary signal for calibrating answer confidence, applying it as reasoning-guided regularization for correct cases and as an overconfidence penalty for incorrect cases. Comprehensive results across ID and OOD settings show that, beyond improving calibration, RL-ARC enables reasoning models to adaptively estimate confidence based on the given question without substantially sacrificing reasoning performance, thereby highlighting the importance of reasoning confidence for training reliable reasoning models.
