---
title: "To See is Not to Learn: Protecting Multimodal Data from Unauthorized Fine-Tuning of Large Vision-Language Models"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 74
published: "2026-11-24T13:00:00+08:00"
link: "https://arxiv.org/abs/2605.14291"
tags: ["MMGuard", "不可学习样本", "多模态版权"]
---

# To See is Not to Learn: Protecting Multimodal Data from Unauthorized Fine-Tuning of Large Vision-Language Models

提出MMGuard，向多模态数据注入不可感知扰动并破坏跨模态绑定，阻止未授权LVLM微调。

[阅读原文](https://arxiv.org/abs/2605.14291)

## 内容

arXiv:2605.14291v2 Announce Type: replace-cross
Abstract: The rapid advancement of Large Vision-Language Models (LVLMs) is increasingly accompanied by unauthorized scraping and training on multimodal web data, posing copyright and privacy risks to data owners. Existing countermeasures, such as machine unlearning and watermarks, are inherently post-hoc approaches that act only after intellectual property infringement has already occurred. In this work, we propose MMGuard to empower data owners to proactively protect their multimodal data against unauthorized LVLM fine-tuning. MMGuard generates unlearnable examples by injecting human-imperceptible perturbations that exploit the learning dynamics of LVLMs. By minimizing the training loss, the perturbation creates an optimization shortcut, causing the model to overfit to the noise and thereby degrading downstream performance when the perturbation is absent during inference. To further strengthen this defense, MMGuard introduces a cross-modal binding disruption, shifting LVLM attention to enforce a spurious correlation between the noise and the training target with theoretical guarantees. MMGuard is evaluated against nine open-source LVLMs across six datasets. Our results demonstrate effective, stealthy, and robust protection under white-box, gray-box, and no-box threat models, establishing a mechanistic advantage in proactively defending against unauthorized fine-tuning exploitation.
