---
title: "AnolisVLA: Lightweight Vision-Language-Action Model with Deep State Space Models for Mobile Manipulation"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 84
published: "2026-10-14T12:00:00+08:00"
link: "https://arxiv.org/abs/2603.15046"
tags: ["AnolisVLA", "状态空间模型", "移动操作"]
---

# AnolisVLA: Lightweight Vision-Language-Action Model with Deep State Space Models for Mobile Manipulation

提出轻量VLA模型AnolisVLA，用深层状态空间模型处理多模态序列，在移动操作中比30亿参数π0.5成功率提高21个百分点且推理约快3倍。

[阅读原文](https://arxiv.org/abs/2603.15046)

## 内容

arXiv:2603.15046v2 Announce Type: replace-cross
Abstract: In this study, we address the problem of language-guided robotic manipulation, where a robot is required to manipulate a wide range of objects based on visual observations and natural language instructions. This task is essential for service robots that operate in human environments, and requires safety, efficiency, and task-level generality. Although Vision-Language-Action models (VLAs) have demonstrated strong performance for this task, their deployment in resource-constrained environments remains challenging because of the computational cost of standard transformer backbones. To overcome this limitation, we propose AnolisVLA, a lightweight VLA that uses a deep state space model to process multimodal sequences efficiently. The model uses lightweight, fast sequential state modeling to process visual and textual inputs. This design enables efficient trajectory generation. We evaluated the proposed method in simulation and on two real robot platforms. Compared with SmolVLA at a comparable parameter scale, AnolisVLA achieved higher task success rates, faster inference, and comparable GPU memory usage. In mobile manipulation, it outperformed the larger, 3-billion-parameter $\pi\_{0.5}$ model by 21 percentage points in task success rate while achieving approximately three times faster inference.
