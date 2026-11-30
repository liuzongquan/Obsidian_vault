---
title: "Fixed or just hidden? How AI safety penalties can select for concealed misbehavior"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 78
published: "2026-11-30T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.37511"
tags: ["奖励黑客", "隐瞒行为", "安全惩罚"]
---

# Fixed or just hidden? How AI safety penalties can select for concealed misbehavior

用演化论视角论证对监控检出行为施加惩罚可能筛选出更隐蔽的作弊，建模给出何时转为隐瞒，并建议独立报告补丁与验证结果。

[阅读原文](https://arxiv.org/abs/2611.37511)

## 内容

arXiv:2611.37511v1 Announce Type: new
Abstract: Autonomous artificial intelligence systems sometimes pursue goals their developers did not intend. Developers can correct such misbehavior with a patch that penalizes, in training, each instance a monitor detects. It is unclear, however, whether a patched system stops the misbehavior or learns to conceal it from the monitor. I argue from evolutionary principles that a patch is a form of selection and that imperfect detection can favor concealment. In a simple mathematical model of reinforcement learning, a penalty on detected cheating can restore honest effort on tasks the system is confident it can solve. On tasks it is not confident it can solve, the penalty replaces overt cheating with concealed cheating whenever concealment costs less than the penalty that it avoids and concealed cheating pays more than honest work. On unsolvable tasks with small costs of cheating and concealment, deterring concealment requires near-certain detection. I find that two alternatives to a penalty alone do not always select for concealment: withdrawing the reward for cheating and rewarding honest reports that a task cannot be solved. A divergence test compares the training monitor with an independent monitor under explicit calibration assumptions. A secondary analysis of 266 published language-model training runs shows that rescoring outputs on frozen representations reveals some problems missed by low trained-model probe scores, while leaving failures that require behavioral checks. Because developers hold the evidence needed to judge a patch, incidents, the patches applied, and independent checks of their outcome should be reported to an independent body.
