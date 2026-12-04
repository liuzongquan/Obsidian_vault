---
title: "Beyond Joint Generation: Learning Visual--Action Consistency in World Action Models for Cross-Embodiment Navigation"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 83
published: "2026-12-04T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.05977"
tags: ["NaviX-WAM", "视觉动作一致性", "跨具身导航"]
---

# Beyond Joint Generation: Learning Visual--Action Consistency in World Action Models for Cross-Embodiment Navigation

提出NaviX-WAM导航世界动作模型，用TCAC与VISTA缓解视觉-动作一致性差距，OpenFly未见测试集成功率由26.2%提升至64.3%。

[阅读原文](https://arxiv.org/abs/2612.05977)

## 内容

arXiv:2612.05977v1 Announce Type: new
Abstract: World action models (WAMs) jointly generate future observations and actions, yet individually plausible outputs may not describe the same physical transition. Existing consistency objectives mainly compare predicted transitions with externally specified or executed actions, leaving mismatches within freely generated visual--action pairs without a direct training objective. We call this the Visual--Action Consistency Gap (VACG) and introduce NaviX-WAM, a navigation WAM that learns within-sample consistency during pre-training and reinforcement-learning post-training. NaviX-WAM represents visual observations and waypoint actions as an interleaved latent sequence in a single diffusion backbone. After bootstrapping locomotion priors from pseudo-trajectories recovered from egocentric videos, Transition-Consistent Anchor Conditioning (TCAC) randomly reveals sparse visual and action anchors and requires the model to complete the remaining sequence under a shared physical transition. Visual--Action Intra-Sample Trajectory Alignment (VISTA) recovers ego-motion from freely generated videos and aligns it with the jointly generated action trajectory, while task-specific rewards preserve navigation performance. The same text-conditioned architecture is separately adapted to ground robots, UAVs, and autonomous vehicles. Across CityWalker, OpenFly, and nuScenes, NaviX-WAM achieves leading or competitive performance, including a $9.3^\circ$ scenario-mean MAOE on CityWalker. On OpenFly test-unseen, it improves success rate from $26.2\%$ to $64.3\%$ and SPL from $18.0\%$ to $52.4\%$ over the benchmark baseline. Ablations in factual and counterfactual settings show that the full model yields the lowest trajectory error, the highest directional agreement, and the strongest response to action interventions, confirming that the gains arise from reducing VACG rather than improving either modality in isolation.
