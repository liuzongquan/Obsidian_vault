---
title: "Confidently Wrong: How False Certainty Shields Against Model Inversion, and a Cheaper Alternative"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 76
published: "2026-11-30T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.36871"
tags: ["模型反演", "OOD置信度", "Input Mixup"]
---

# Confidently Wrong: How False Certainty Shields Against Model Inversion, and a Cheaper Alternative

发现三类防御通过OOD假确信降低反演攻击准确率，但带来开集识别可靠性风险，Input Mixup为更优替代。

[阅读原文](https://arxiv.org/abs/2611.36871)

## 内容

arXiv:2611.36871v1 Announce Type: cross
Abstract: Model inversion attacks (MIAs) reconstruct private training data from trained models, motivating a range of training-based defenses. These defenses are typically judged by how much they reduce attack accuracy, leaving open why they work and what they cost. We study these questions through the lens of out-of-distribution (OOD) confidence. We find that three representative defenses built on different principles, namely BiDO, MIDRE, and Neg.LS, all exhibit false certainty: they assign high confidence to natural OOD samples, such as faces of unseen individuals. Within each defense, higher OOD confidence is strongly associated with lower attack accuracy. By analyzing confidence landscapes and inversion trajectories, we show that false certainty extends high target-class confidence to regions far from the target, so the attack saturates prematurely before reaching it, and temperature-scaling interventions support this link in both directions. However, this resistance comes at a cost: the defended models confidently match unseen individuals to known identities, a reliability risk for open-set face recognition. We further identify an alternative route to inversion resistance through Input Mixup, which achieves the lowest attack accuracy in 7 of 8 settings while keeping OOD confidence at or below that of an undefended model. This demonstrates that strong inversion resistance can be achieved without incurring the OOD reliability cost associated with overconfidence-based defenses.
