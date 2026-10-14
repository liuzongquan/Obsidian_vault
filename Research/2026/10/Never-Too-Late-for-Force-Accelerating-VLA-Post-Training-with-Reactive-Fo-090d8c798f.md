---
title: "Never Too Late for Force: Accelerating VLA Post-Training with Reactive Force Injection"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 80
published: "2026-10-14T12:00:00+08:00"
link: "https://arxiv.org/abs/2607.14236"
tags: ["LIFT", "力反馈", "VLA后训练"]
---

# Never Too Late for Force: Accelerating VLA Post-Training with Reactive Force Injection

提出LIFT，为预训练VLA嫁接反应式力专家并施加因果力记忆，结合在线DAgger提升接触丰富操作成功率。

[阅读原文](https://arxiv.org/abs/2607.14236)

## 内容

arXiv:2607.14236v3 Announce Type: replace-cross
Abstract: Pretrained vision-language-action (VLA) policies provide strong language-conditioned manipulation knowledge, but they remain largely vision-driven and can struggle once manipulation enters contact states where the scene is occluded, depth is ambiguous, or small force errors push execution off the offline demonstration distribution. We present LIFT (Late Reactive Injection of Force for VLA Post-Training), a force-aware post-training framework that adds contact reactivity to a pretrained VLA policy while preserving its output at initialization. LIFT grafts a reactive action expert beside the original action expert, initializes it from pretrained action weights, and injects recent 6D end-effector force through causal force memory and zero-initialized cross attention, enabling actions to be refreshed during execution. To address the policy-dependent distribution shift of contact feedback, LIFT further couples reactive force injection with an online DAgger loop that trains on a mixture of offline task-alignment data and human-corrected online rollouts. Across towel folding, book insertion, and Hanoi ring placement, LIFT learns faster and reaches higher peak and final performance than vision-only DAgger, while ablations show that reactive force memory and online corrective data are both important for robust contact-rich manipulation. Our code is publicly available at https://github.com/y-wng/lift
