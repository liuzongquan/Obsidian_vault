---
title: "Label-free Self-repair of Visual Fragility in World Action Models"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 84
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.39284"
tags: ["ROOT", "世界动作模型", "无标签修复"]
---

# Label-free Self-repair of Visual Fragility in World Action Models

提出ROOT在输入阶段插入轻量适配器，无标签修复世界动作模型视觉脆弱性，真实机器人成功率从36.7%升至93.3%。

[阅读原文](https://arxiv.org/abs/2611.39284)

## 内容

arXiv:2611.39284v1 Announce Type: new
Abstract: When a world action model (WAM) drops from 147 successes to 14? It is to change only the color and texture of the table. A near-perfect WAM is paralyzed. Significantly, we find that, in most WAMs, the site where such a visual shift is "read out" tends to lie in the later half of the network. Accurately inserting a lightweight adapter at the input stage achieves a repair effect close to that of full-network fine-tuning. Building on this, we propose ROOT (Repair at the Origin with Own Targets). ROOT forces the model to shift to its original predictions on visual fragility conditions, enabling normal task completion across diverse appearances. Remarkably, ROOT is label-free without action labels, target data, or architecture modifications. Repair location, training duration, and deployment strength are all automatically configured by ROOT. ROOT lifts Faster-WAM's success on recolored, flattened tables from single digits to near-perfect. On LIBERO-Plus, ROOT achieves the largest gain to date for a post-hoc repair (+25.9pp). For Streaming-WAM, under unseen conditions, and on GE-Act on CALVIN in a second simulator, ROOT yields gains of 55.8 pp and 21.6 pp. On real robots, the success rate is raised from 36.7% to 93.3% over 180 trials.
