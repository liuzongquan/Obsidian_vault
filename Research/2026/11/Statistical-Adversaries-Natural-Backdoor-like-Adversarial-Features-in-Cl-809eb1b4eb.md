---
title: "Statistical Adversaries: Natural Backdoor-like Adversarial Features in Clean Vision Datasets"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 80
published: "2026-11-18T13:00:00+08:00"
link: "https://arxiv.org/abs/2607.05516"
tags: ["统计对抗样本", "ImageNet", "数据集审计"]
---

# Statistical Adversaries: Natural Backdoor-like Adversarial Features in Clean Vision Datasets

在ImageNet中发现与标签强相关的自然统计信号，可像后门触发器般预测性改变模型输出。

[阅读原文](https://arxiv.org/abs/2607.05516)

## 内容

arXiv:2607.05516v3 Announce Type: replace-cross
Abstract: Model-specific adversarial attacks have been extensively studied. We study a different failure mode: naturally occurring statistical signals in vision data that can behave as backdoor-like triggers without being maliciously inserted. We call these signals statistical adversaries. We analyse ImageNet to find patterns that are strongly linked to certain labels. We then use statistical controls to remove random correlations from our candidate signals. Finally, we demonstrate that these signals directly and predictably alter model predictions. These statistical adversaries are more targeted than generic corruptions and transfer across different model architectures. This suggests that some vulnerabilities are driven by dataset structure and distribution rather than a single model's idiosyncrasies. We conclude that ordinary datasets can contain exploitable adversarial surfaces even in the absence of poisoning, and suggest that dataset audits should treat spurious structure not only as a source of bias or interpretability failure, but also as a latent attack surface for vision models.
