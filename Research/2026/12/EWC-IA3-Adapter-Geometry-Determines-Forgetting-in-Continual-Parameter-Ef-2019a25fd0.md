---
title: "EWC-IA3: Adapter Geometry Determines Forgetting in Continual Parameter-Efficient Fine-Tuning"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 76
published: "2026-12-04T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.04849"
tags: ["IA3", "持续学习", "适配器几何"]
---

# EWC-IA3: Adapter Geometry Determines Forgetting in Continual Parameter-Efficient Fine-Tuning

发现LoRA的参数耦合会加剧持续学习遗忘，而IA3可保留对角占优Fisher结构，结合EWC在ImageNet-R流上达72.02%。

[阅读原文](https://arxiv.org/abs/2612.04849)

## 内容

arXiv:2612.04849v1 Announce Type: cross
Abstract: Continual PEFT methods often treat forgetting as a standalone problem, adding mechanisms to isolate task updates while largely overlooking adapter parameterization. We find that pretrained models naturally exhibit a diagonal-dominant activation-space Fisher, which should reduce cross-task interference. Unfortunately, we show that LoRA induces interference through the cross-factor coupling of its parameterization. Instead, the diagonal-dominant Fisher structure of the pretrained model is preserved by IA$^3$, maintaining the favorable geometry of pretrained features. When IA$^3$ is trained sequentially, it does not introduce additional cross-task interference, even without an explicit interference-control mechanism. On the 100-task ImageNet-R stream, IA$^3$ adapted sequentially (Seq-IA$^3$) reaches 65.21% accuracy, close to the strongest continual learning baseline at 66.62%. Furthermore, the diagonal-dominant Fisher structure of IA$^3$ aligns naturally with EWC's diagonal approximation; incorporating EWC enables IA$^3$ to further improve accuracy to 72.02% on the same benchmark stream. In vision-language experiments, it achieves the strongest continual learning performance while retaining zero-shot transfer capabilities. Overall, this paper shows that parameterization matters in continual learning, and suboptimal PEFT adapters can increase forgetting by adding parameter coupling. Code is available at https://github.com/atlas-luiss/EWC-IA3.
