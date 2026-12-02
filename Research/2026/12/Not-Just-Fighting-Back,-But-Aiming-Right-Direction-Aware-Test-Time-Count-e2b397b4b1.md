---
title: "Not Just Fighting Back, But Aiming Right: Direction-Aware Test-Time Counterattacks for Robust Vision-Language Models"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 77
published: "2026-12-02T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.01026"
tags: ["测试时反攻", "CLIP鲁棒性", "对抗鲁棒"]
---

# Not Just Fighting Back, But Aiming Right: Direction-Aware Test-Time Counterattacks for Robust Vision-Language Models

针对CLIP等视觉语言模型提出方向感知的测试时反攻目标，用吸引与排斥项引导表征回到正确类别，提升零样本对抗鲁棒性。

[阅读原文](https://arxiv.org/abs/2612.01026)

## 内容

arXiv:2612.01026v1 Announce Type: new
Abstract: This paper investigates zero-shot robustness in vision-language models. Although models such as CLIP exhibit strong zero-shot capabilities, they remain vulnerable to perturbations. Recent test-time counterattack (TTC) methods improve robustness by moving representations away from adversarial regions. Without a specified target direction, however, this movement may lead representations into incorrect class regions. We address this limitation with a direction-aware objective comprising complementary attraction and repulsion. The attraction term uses a stable semantic anchor, constructed from transformation-consistent visual and fine-grained textual features, to guide representations toward the target class. The repulsion term uses weighted class textual prototype features to push representations away from untargeted classes, assigning the greatest weight to the least similar class. Together, these components transform test-time counterattacking from undirected escape into semantically guided recovery. Extensive experiments across diverse datasets and different attack settings show that the proposed plug-and-play module consistently improves the adversarial robustness of existing TTC-based methods.
