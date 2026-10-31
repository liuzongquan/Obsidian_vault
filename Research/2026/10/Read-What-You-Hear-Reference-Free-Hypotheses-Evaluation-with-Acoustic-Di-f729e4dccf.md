---
title: "Read What You Hear: Reference-Free Hypotheses Evaluation with Acoustic Discrepancy"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 78
published: "2026-10-30T12:00:00+08:00"
link: "https://arxiv.org/abs/2606.04680"
tags: ["READ", "ASR评估", "声学差异"]
---

# Read What You Hear: Reference-Free Hypotheses Evaluation with Acoustic Discrepancy

提出无参考的READ指标，用TTS模型计算语音与文本假设的声学差异，可改进ASR输出并降低最高20%的相对错误率。

[阅读原文](https://arxiv.org/abs/2606.04680)

## 内容

arXiv:2606.04680v2 Announce Type: replace-cross
Abstract: Automatic speech recognition systems commonly rely on reference transcriptions for evaluation, while reference-free approaches often depend on internal confidence estimation or auxiliary language models. We propose READ (Reference-free Hypothesis Evaluation with Acoustic Discrepancy), a novel metric that evaluates ASR hypotheses directly from the speech signal. READ emphasizes the acoustic grounding of hypotheses. It uses a pretrained auto-regressive TTS model to compute the conditional likelihood of speech tokens given a text hypothesis, to measure fine-grained acoustic discrepancy between speech and text. Without additional training, READ can be applied for hypothesis refinement. Experiments show that READ correlates with specific recognition errors and improves ASR outputs, achieving up to 20\% relative error rate reduction, with particularly strong gains under noisy conditions.
