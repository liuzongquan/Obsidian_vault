---
title: "Beyond the Dominant Label: Recovering Coexisting Lesion Evidence with Multiple Instance Learning"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 79
published: "2026-10-16T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.22091"
tags: ["DomSet-MIL", "多实例学习", "共存病灶"]
---

# Beyond the Dominant Label: Recovering Coexisting Lesion Evidence with Multiple Instance Learning

论文提出DomSet-MIL，建模主导标签机制以恢复全切片中并存病灶证据。

[阅读原文](https://arxiv.org/abs/2610.22091)

## 内容

arXiv:2610.22091v1 Announce Type: new
Abstract: Whole-slide images may contain coexisting lesions, yet weak supervision typically provides only the most severe diagnosis. We formulate this setting as dominant-label multiple instance learning, where the observed label is the maximum-severity element of a latent lesion set. Standard multiclass MIL treats it as a complete one-hot description and therefore suppresses lower-severity evidence whenever it co-occurs with a dominant lesion. We propose DomSet-MIL, a label-aware framework that aligns the annotation mechanism across bag and instance levels. Dominant-Label Censored Likelihood models the reported diagnosis without declaring unreported lesions absent. Severity-Ordered Residual Routing assigns patch evidence from high to low severity and preserves residual support for secondary findings, while top-$q$ pooling links local routing scores to bag prediction. Experiments across natural and controlled settings show that DomSet-MIL achieves state-of-the-art performance in dominant-label prediction while more effectively recovering latent coexisting-lesion evidence. These findings demonstrate that modeling the dominant-label mechanism can improve diagnostic prediction without sacrificing clinically meaningful secondary findings.
