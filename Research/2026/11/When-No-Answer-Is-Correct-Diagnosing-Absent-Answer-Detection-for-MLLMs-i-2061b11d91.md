---
title: "When No Answer Is Correct: Diagnosing Absent Answer Detection for MLLMs in Video Understanding"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 79
published: "2026-11-03T13:00:00+08:00"
link: "https://arxiv.org/abs/2606.08239"
tags: ["缺失答案检测", "视频理解", "多模态"]
---

# When No Answer Is Correct: Diagnosing Absent Answer Detection for MLLMs in Video Understanding

诊断多模态模型在视频问答中答案不存在时的行为，发现模型普遍选择看似合理的干扰项，且时序推理与更密采样下失败更严重。

[阅读原文](https://arxiv.org/abs/2606.08239)

## 内容

arXiv:2606.08239v2 Announce Type: replace
Abstract: Multimodal large language models (MLLMs) have made substantial advancements in video understanding, yet the reliability of their responses remains underexplored. This work presents a diagnostic study of absent answer detection for MLLMs in video understanding, where the correct answer is deliberately excluded from the candidate set and a reliable model is expected to recognize that no valid option exists. We evaluate the absent answer detection behavior under three settings: multiple-choice questions augmented with a ``None of the Above'' option, open-ended generation with a detection instruction, and standard evaluation without any guidance. Across a diverse set of models and benchmarks, we find that MLLMs overwhelmingly select plausible distractors rather than detecting the absent answer. This failure is more pronounced in temporal reasoning tasks and worsens with denser frame sampling. We further explore chain-of-thought prompting as a mitigation strategy and find that while it substantially improves detection rates, performance remains unsatisfactory, suggesting that prompting-based strategies alone are insufficient to fully address this limitation. These findings expose a systematic failure in absent answer detection and highlight the need for explicit detection mechanisms in multimodal systems.
