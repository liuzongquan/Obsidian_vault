---
title: "Enhancing Latent World Models with Associative Memory"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 79
published: "2026-10-15T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.19683"
tags: ["世界模型", "联想记忆", "长时序规划"]
---

# Enhancing Latent World Models with Associative Memory

提出在JEPA式潜在世界模型中引入内容可寻址记忆库，用槽多样性与时间均衡损失防止坍塌，在四个长时序规划任务达SOTA。

[阅读原文](https://arxiv.org/abs/2610.19683)

## 内容

arXiv:2610.19683v1 Announce Type: cross
Abstract: World models trained via latent dynamics offer a scalable path for embodied planning, yet existing methods suffer from representational collapse, computational overhead, and limited long-horizon capability. We introduce a memory-enhanced latent world model that augments JEPA-style prediction with a content-addressable memory bank. Our approach learns high-level representations directly from observations, operating at multiple temporal scales within a shared latent space, and conditions predictions via adaptive layer normalization. To prevent collapse and ensure effective memory usage, we design two complementary losses that encourage slot diversity and balanced temporal utilization. Experiments on PushT, Tworoom, Reacher, and OGBCube demonstrate that our method achieves state-of-the-art performance with a lightweight architecture, outperforming conventional latent world models on long-horizon planning tasks.
