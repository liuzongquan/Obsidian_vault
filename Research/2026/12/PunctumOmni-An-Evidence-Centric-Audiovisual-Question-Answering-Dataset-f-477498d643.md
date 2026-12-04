---
title: "PunctumOmni: An Evidence-Centric Audiovisual Question Answering Dataset for Temporally Grounded Omni-MLLMs"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 79
published: "2026-12-04T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.05855"
tags: ["PunctumOmni", "音视频问答", "时序定位"]
---

# PunctumOmni: An Evidence-Centric Audiovisual Question Answering Dataset for Temporally Grounded Omni-MLLMs

发布PunctumOmni音视频问答数据集与基准，微调Qwen2.5-Omni后时序证据mIoU 38.02%。

[阅读原文](https://arxiv.org/abs/2612.05855)

## 内容

arXiv:2612.05855v1 Announce Type: new
Abstract: Correct answers alone do not establish whether omni-modal large language models (omni-MLLMs) identify the audiovisual evidence supporting their predictions. We introduce PunctumOmni, a dataset constructed entirely with open-weight models that provides explicit supervision for temporal evidence grounding and answer prediction, together with PunctumOmni-Bench, a human-reviewed benchmark that jointly challenges both capabilities. Using the PunctumOmni dataset, we also develop PunctumOmni models through supervised fine-tuning (SFT) of Qwen2.5-Omni, Qwen3-Omni, and MiniCPM-o-4.5, and reinforcement learning (RL) of Qwen2.5-Omni, improving temporal evidence grounding and joint answer--evidence performance. On PunctumOmni-Bench, our Qwen2.5-Omni-based PunctumOmni model trained with SFT followed by RL achieves 38.02% mIoU, improving temporal evidence grounding by 29.93 percentage points over the base model and surpassing Gemini-2.5-Pro and Gemini-3.5-Flash by 13.41 and 5.27 percentage points, respectively. Extensive evaluations on external benchmarks demonstrate temporal grounding transfer and gains in answer accuracy. PunctumOmni-Bench remains challenging, with the best evaluated model achieving only 38.02% mIoU.
