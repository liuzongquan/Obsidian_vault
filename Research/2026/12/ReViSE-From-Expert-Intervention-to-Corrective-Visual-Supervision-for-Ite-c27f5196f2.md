---
title: "ReViSE: From Expert Intervention to Corrective Visual Supervision for Iterative Policy Improvement"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 81
published: "2026-12-02T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.01887"
tags: ["ReViSE", "VLA策略", "纠正性视觉监督"]
---

# ReViSE: From Expert Intervention to Corrective Visual Supervision for Iterative Policy Improvement

提出ReViSE，用前沿VLM对失败轨迹生成纠正性视觉监督，LIBERO-PRO提升8.40%，真实零售任务提升11.73%。

[阅读原文](https://arxiv.org/abs/2612.01887)

## 内容

arXiv:2612.01887v1 Announce Type: new
Abstract: To adapt pretrained vision-language-action (VLA) policies to new environments, self-improvement methods train on rollouts collected by the policies themselves. Successful rollouts tend to come from cases the policy can already handle, leaving little direct supervision for challenging cases where it repeatedly fails. Some methods address these failures by directly correcting action trajectories, often requiring expert intervention or repeated queries to external models. To reduce the cost of policy correction, we introduce Reflective Visual Supervision for Embodied Policies (ReViSE), an iterative framework that co-trains a VLA policy on corrective vision-language examples from its own failed rollouts. A frontier vision-language model diagnoses failed rollouts offline and guides the annotation of what to manipulate, how to approach it, and how to interact with it under the original instruction. We co-train the policy on corrective VQA generated from failed rollouts and on action data from successful and instruction-relabeled failed rollouts, improving the shared backbone for action prediction. On LIBERO-PRO, ReViSE improves over three rounds and surpasses the strongest baseline by 8.40% under task perturbations at the same rollout budget. On real-world retail tasks, three iterations of ReViSE raise the success rate by 11.73% over rejection sampling fine-tuning.
