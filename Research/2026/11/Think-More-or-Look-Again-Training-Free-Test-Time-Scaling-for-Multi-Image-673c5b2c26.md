---
title: "Think More or Look Again? Training-Free Test-Time Scaling for Multi-Image Medical Reasoning"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 81
published: "2026-11-30T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.36166"
tags: ["分阶段视觉推理", "医学VQA", "测试时扩展"]
---

# Think More or Look Again? Training-Free Test-Time Scaling for Multi-Image Medical Reasoning

研究无需训练的分阶段视觉推理，按序呈现MRI序列使Qwen3.5-9B和InternVL3.5-8B准确率提升。

[阅读原文](https://arxiv.org/abs/2611.36166)

## 内容

arXiv:2611.36166v1 Announce Type: new
Abstract: Medical image interpretation often requires integrating complementary evidence distributed across multiple imaging sequences. Although test-time scaling may improve model performance by allocating additional inference computation, extending textual reasoning alone can reduce visual grounding. We study staged visual inference, a training-free strategy in which a vision-language model first interprets one imaging sequence and subsequently receives complementary images while preserving its inference prefix. Experiments with Qwen3.5-9B and InternVL3.5-8B on a balanced cohort of 90 patients with brain MRI examinations show that the timing and direction of evidence presentation materially affect diagnostic performance. Presenting T2 before T1CE improves balanced accuracy over the corresponding joint-input baseline by 16.7 and 11.1 percentage points for Qwen3.5-9B and InternVL3.5-8B, respectively. These gains are not reproduced by text-only continuation, which consistently increases prediction instability and reduces accuracy. Built-in thinking also incurs substantially greater token and latency costs and can degrade staged inference. Evaluation on prostate and liver MRI demonstrates that the benefits transfer selectively across datasets and models. Overall, staged visual presentation can support diagnostic revision without retraining or architectural modification, but its effectiveness depends on sequence order, model behavior, and the clinical task.
