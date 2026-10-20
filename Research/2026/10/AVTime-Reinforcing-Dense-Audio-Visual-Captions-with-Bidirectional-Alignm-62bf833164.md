---
title: "AVTime: Reinforcing Dense Audio-Visual Captions with Bidirectional Alignment"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 74
published: "2026-10-20T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.26046"
tags: ["AVTime", "视听密集描述", "双向对齐"]
---

# AVTime: Reinforcing Dense Audio-Visual Captions with Bidirectional Alignment

论文构建AVTime-50K数据集与双向时序语义对齐奖励训练的AVTime模型，并提出双向评测基准AVTime-Bench。

[阅读原文](https://arxiv.org/abs/2610.26046)

## 内容

arXiv:2610.26046v1 Announce Type: new
Abstract: Dense temporal audio-visual captioning is important for multimodal video understanding and generation. However, prior work is constrained by three main limitations: (1) the lack of a dataset combining high temporal resolution, longer videos, and bidirectional alignment between time and events; (2) the reliance of most existing RL methods on checklists; and (3) the lack of a benchmark that bidirectionally evaluates event semantic correctness and temporal accuracy. To address these challenges, we propose: (1) AVTime-50K, a high-quality 50K-scale dataset with temporally precise, semantically accurate captions and longer videos; (2) AVTime, a state-of-the-art model optimized with a novel Bidirectional Temporal-Semantic Alignment (BiTSA) reward that imposes explicit bidirectional constraints between time and events; and (3) AVTime-Bench, a specialized benchmark that introduces a novel bidirectional evaluation of temporal accuracy and semantic correctness. Our code, models, and datasets are available at https://huggingface.co/collections/Apryle/avtime.
