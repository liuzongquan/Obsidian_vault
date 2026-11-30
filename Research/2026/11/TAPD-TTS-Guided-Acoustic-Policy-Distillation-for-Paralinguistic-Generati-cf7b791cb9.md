---
title: "TAPD: TTS-Guided Acoustic Policy Distillation for Paralinguistic Generation in Speech Language Models"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 80
published: "2026-11-30T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.36091"
tags: ["TAPD", "语音语言模型", "声学蒸馏"]
---

# TAPD: TTS-Guided Acoustic Policy Distillation for Paralinguistic Generation in Speech Language Models

提出TAPD，用冻结可控TTS作声学教师对学生 rollout 分块打分，实现异构声学策略蒸馏。

[阅读原文](https://arxiv.org/abs/2611.36091)

## 内容

arXiv:2611.36091v1 Announce Type: new
Abstract: TTS-synthesized speech has become a common source of supervision for fine-tuning speech language models. However, this kind of TTS-synthetic SFT treats TTS models only as offline teachers and provides no feedback on the student's online generation, leaving the student's on-policy acoustic errors such as flattened emotion, unstable speaking rate, and inappropriate loudness uncorrected. We propose TAPD, a TTS-guided acoustic policy distillation framework that uses a frozen controllable TTS model as a lightweight acoustic teacher for speech LLM (student) post-training. After each student rollout, TAPD evaluates the cumulative speech prefix at each audio-chunk boundary and assigns the tail-region teacher-forcing NLL associated with the newly appended chunk as localized feedback. This feedback is mapped to the student's audio-token policy without requiring shared tokenization, output space, or teacher logits, enabling heterogeneous acoustic distillation. Experiments on multiple paralinguistic dimensions with two TTS teachers show that TAPD consistently achieves the best student-side average instruction-following rate. It outperforms matched TTS-synthetic SFT by 5.53 and 5.06 percentage points under the two teacher settings, respectively. Score validation and ablation studies further confirm the effectiveness of TTS-derived acoustic feedback, chunk-level credit assignment, and selective distillation.
