---
title: "LCPNet: Latent Consistent Proximal Unfolding Network for Infrared Small Target Detection"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 71
published: "2026-10-17T12:00:00+08:00"
link: "https://arxiv.org/abs/2607.04603"
tags: ["LCPNet", "红外小目标", "展开网络"]
---

# LCPNet: Latent Consistent Proximal Unfolding Network for Infrared Small Target Detection

提出隐空间一致近端展开网络检测红外小目标，低秩先验在隐空间展开，四个公开基准上低虚警且效率有竞争力。

[阅读原文](https://arxiv.org/abs/2607.04603)

## 内容

arXiv:2607.04603v3 Announce Type: replace-cross
Abstract: Infrared small target detection (IRSTD) aims to identify long distance small targets from complex infrared backgrounds, and is a fundamental task in remote sensing. Deep learning methods have improved IRSTD by learning discriminative image-to-mask mappings, but such feed-forward designs often underuse physical decomposition structure between targets and backgrounds. Deep unfolding methods partially address this issue by embedding model-driven iterations into neural networks, yet existing designs still operate mainly in image domain and use updates and memory mechanisms that are not fully coupled with underlying optimization process. To address these limitations, we propose Latent Consistent Proximal unfolding network (LCPNet). First, we verify that low-rank prior remains valid in latent representations and perform unfolding in this space, preserving physical constraint while avoiding repeated compression of intermediate states. Second, we derive a Latent Consistent Proximal (LCP) solver that evolves each latent variable from its previous state rather than reconstructing through an indirect residual, and stabilizes small target updates through task-adaptive normalization and gain control. Third, we introduce Shared Optimization Memory (SOM), a common historical state shared by all decomposition variables to provide coordinated guidance across unfolding stages. Extensive experiments on four public benchmarks demonstrate that LCPNet achieves accurate and robust detection with low false-alarm rates, together with competitive efficiency among high-accuracy deep unfolding methods. Model and code are available at Model and code are available at https://github.com/Tianfang-Zhang/LCPNet.
