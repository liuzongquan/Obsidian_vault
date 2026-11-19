---
title: "I2I Backdoor: Backdoor Attacks against Image-to-Image Tasks"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 73
published: "2026-11-19T13:00:00+08:00"
link: "https://arxiv.org/abs/2407.10445"
tags: ["I2I后门", "通用对抗扰动", "图像到图像"]
---

# I2I Backdoor: Backdoor Attacks against Image-to-Image Tasks

首次研究图像到图像网络的后门攻击，用通用对抗扰动作触发器并扩展至分类与检测等下游任务。

[阅读原文](https://arxiv.org/abs/2407.10445)

## 内容

arXiv:2407.10445v2 Announce Type: replace-cross
Abstract: With the rapid development of deep learning technology, deep learning-based Image-to-Image (I2I) networks have become the predominant choice for I2I tasks like image super-resolution and denoising. Despite their remarkable performance, the security of I2I networks has not been thoroughly investigated. While some studies have probed their susceptibility to adversarial attacks, none have explored the backdoor attack against I2I networks, which is a more stealthy and severe threat. In this work, for the first time, we comprehensively investigate the vulnerability of I2I networks to backdoor attacks. We propose a backdoor attack against I2I tasks, where the backdoored I2I network behaves normally on clean input images, yet outputs a specific inappropriate image when the backdoor trigger appears on the input image. To achieve such an I2I backdoor attack, we design a universal adversarial perturbation (UAP) generation algorithm for I2I networks, where the generated UAP is used as the trigger for the I2I backdoor. Besides, multi-task learning (MTL) with dynamic weighting methods is employed in the backdoor training process to gain better results. Expanding our focus beyond I2I tasks, we extend our I2I backdoor to attack downstream tasks, including image classification and object detection. Specifically, the backdoor-triggered image processed by the backdoored image denoising network can fool the downstream image classifiers and object detectors. Extensive experiments demonstrate the effectiveness of the I2I backdoor on state-of-the-art I2I network architectures as well as the robustness against different backdoor defenses.
