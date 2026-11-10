---
title: "Who Needs Labels? Adapting Vision Foundation Models With the Metadata You Already Have"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 80
published: "2026-11-10T13:00:00+08:00"
link: "https://arxiv.org/abs/2606.05107"
tags: ["FINO", "视觉基础模型", "元数据弱监督"]
---

# Who Needs Labels? Adapting Vision Foundation Models With the Metadata You Already Have

用已有元数据弱监督适配视觉基础模型，在显微、遥感、野生动物与医学影像上优于基线。

[阅读原文](https://arxiv.org/abs/2606.05107)

## 内容

arXiv:2606.05107v2 Announce Type: replace-cross
Abstract: We propose a label-free approach to adapt powerful but generic vision foundation models to specialized scientific domains. Standard supervised fine-tuning is often ill-suited to these settings: labels are scarce, and task-specific training can reduce the generality needed to cope with complex domain shifts. We instead leverage metadata to adapt representations to new domains in a weakly-supervised manner. Our method, FINO, combines a standard self-supervised objective with flexible metadata guidance that handles both highly granular discrete metadata and continuous metadata. It encourages the representation to preserve informative factors while suppressing spurious ones. Across subcellular fluorescence microscopy, Earth observation, wildlife monitoring, and medical imaging, FINO outperforms matched self-supervised and fully supervised adaptation baselines. Complete-adaptation repeats confirm consistent performance across domains. Without task labels for backbone adaptation, FINO also obtains higher reported scores than selected specialised systems on three domains and matches the fourth under differing cross-paper protocols. Code is available at github.com/facebookresearch/dinov3/tree/FINO.
