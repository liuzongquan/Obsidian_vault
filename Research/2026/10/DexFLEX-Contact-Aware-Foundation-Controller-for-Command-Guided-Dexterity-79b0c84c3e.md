---
title: "DexFLEX: Contact-Aware Foundation Controller for Command-Guided Dexterity"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 78
published: "2026-10-15T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.14372"
tags: ["DexFLEX", "接触感知控制", "灵巧操作"]
---

# DexFLEX: Contact-Aware Foundation Controller for Command-Guided Dexterity

提出接触感知基础控制器DexFLEX，将上游指尖运动草案视为意图证据并预测短时接触后果，把真实遥操作成功率从29.2%提升至78.3%，策略学习成功率达46.7%。

[阅读原文](https://arxiv.org/abs/2610.14372)

## 内容

arXiv:2610.14372v1 Announce Type: cross
Abstract: Dexterous robot hands can receive useful motion intent from teleoperation or learned policies, but successful execution also depends on contact decisions that these commands rarely specify. We introduce DexFLEX, a contact-aware foundation controller that turns upstream fingertip-motion drafts into contact-consistent joint commands. Instead of treating a draft as a trajectory to copy, DexFLEX treats it as evidence about intent: from the current tactile-proprioceptive state, it proposes feasible short-horizon motion chunks, predicts their contact consequences, and selects the candidate that best follows the command while preserving future contact stability. At inference time, a simple Draft-Dream-Select procedure combines pure-prior proposals for recovery with draft-seeded proposals for responsiveness, then decodes the selected motion into executable joint-space targets. Across degraded-command simulation, real-world shared control, and visuomotor policy learning, the same trained controller improves robustness without retraining, increasing real-world teleoperation success from 29.2% to 78.3% and reaching 46.7% policy-learning success, 3.5 times direct joint-action prediction, and 1.56 times prior-only correction. Videos are available at dex-flex.github.io.
