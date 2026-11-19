---
title: "Generating Adversarial Events: A Motion-Aware Point Cloud Framework"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 72
published: "2026-11-19T13:00:00+08:00"
link: "https://arxiv.org/abs/2602.08230"
tags: ["MA-ADV", "事件相机", "对抗攻击"]
---

# Generating Adversarial Events: A Motion-Aware Point Cloud Framework

提出MA-ADV，首次借点云表示生成事件相机对抗样本，扩散平滑扰动并在最小代价下达到100%攻击成功率。

[阅读原文](https://arxiv.org/abs/2602.08230)

## 内容

arXiv:2602.08230v2 Announce Type: replace-cross
Abstract: Event cameras have been widely adopted in safety-critical domains such as autonomous driving, robotics, and human-computer interaction. A pressing challenge arises from the vulnerability of deep neural networks to adversarial examples, which poses a significant threat to the reliability of event-based systems. Nevertheless, research into adversarial attacks on events is scarce. This is primarily due to the non-differentiable nature of mainstream event representations, which hinders the extension of gradient-based attack methods. In this paper, we propose MA-ADV, a novel \textbf{M}otion-\textbf{A}ware \textbf{Adv}ersarial framework. To the best of our knowledge, this is the first work to generate adversarial events by leveraging point cloud representations. MA-ADV accounts for high-frequency noise in events and employs a diffusion-based approach to smooth perturbations, while fully leveraging the spatial and temporal relationships among events. Finally, MA-ADV identifies the minimal-cost perturbation through a combination of sample-wise Adam optimization, iterative refinement, and binary search. Extensive experimental results validate that MA-ADV ensures a 100\% attack success rate with minimal perturbation cost, and also demonstrate enhanced robustness against defenses, underscoring the critical security challenges facing future event-based perception systems.
