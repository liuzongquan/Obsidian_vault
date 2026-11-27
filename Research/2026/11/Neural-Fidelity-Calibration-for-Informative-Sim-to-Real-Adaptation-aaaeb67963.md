---
title: "Neural Fidelity Calibration for Informative Sim-to-Real Adaptation"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 76
published: "2026-11-27T13:00:00+08:00"
link: "https://arxiv.org/abs/2504.08604"
tags: ["NFC", "仿真到现实", "扩散模型校准"]
---

# Neural Fidelity Calibration for Informative Sim-to-Real Adaptation

提出神经保真度校准NFC，用条件扩散模型在线校准仿真物理系数与残差域，实现雪地断轴等极端条件下的鲁棒导航。

[阅读原文](https://arxiv.org/abs/2504.08604)

## 内容

arXiv:2504.08604v2 Announce Type: replace-cross
Abstract: Deep reinforcement learning can seamlessly transfer agile locomotion and navigation skills from the simulator to real world. However, bridging the sim-to-real gap with domain randomization or adversarial methods often demands expert physics knowledge to ensure policy robustness. Even so, cutting-edge simulators may fall short of capturing every real-world detail, and the reconstructed environment may introduce errors due to various perception uncertainties. To address these challenges, we propose Neural Fidelity Calibration (NFC), a novel framework that employs conditional score-based diffusion models to calibrate simulator physical coefficients and residual fidelity domains online during robot execution. Specifically, the residual fidelity reflects the simulation model shift relative to the real-world dynamics and captures the uncertainty of the perceived environment, enabling us to sample realistic environments under the inferred distribution for policy fine-tuning. Our framework is informative and adaptive in three key ways: (a) we fine-tune the pretrained policy only under anomalous scenarios, (b) we build sequential NFC online with the pretrained NFC's proposal prior, reducing the diffusion model's training burden, and (c) when NFC uncertainty is high and may degrade policy improvement, we leverage optimistic exploration to enable hallucinated policy optimization. Our framework achieves superior simulator calibration precision compared to state-of-the-art methods across diverse robots with high-dimensional parametric spaces. We study the critical contribution of residual fidelity to policy improvement in simulation and real-world experiments. Notably, our approach demonstrates robust robot navigation under challenging real-world conditions, such as a broken wheel axle on snowy surfaces.
