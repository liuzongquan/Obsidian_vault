---
title: "Diagnosing and Mitigating Long-Session Degradation in Full-Duplex Speech Models"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 80
published: "2026-10-27T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.34991"
tags: ["全双工语音", "长会话退化", "LoRA"]
---

# Diagnosing and Mitigating Long-Session Degradation in Full-Duplex Speech Models

用闭环评测刻画全双工语音模型长会话中响应性、内容质量与音色一致性退化，提出LoRA自蒸馏与双分辨率上下文，KV缓存增长降超90%。

[阅读原文](https://arxiv.org/abs/2610.34991)

## 内容

arXiv:2610.34991v1 Announce Type: new
Abstract: End-to-end full-duplex spoken dialogue models enable natural, real-time spoken interactions with interruptions, backchannels, and overlapping speech. Prior evaluations have assessed diverse interaction capabilities and identified some degradation patterns across conversational turns. However, how model behavior evolves over extended sessions remains insufficiently understood. In this work, we address this gap by systematically characterizing long-session degradation and developing efficient methods to mitigate it. We introduce a closed-loop evaluation framework for long-session stability and apply it to several publicly available full-duplex speech models, revealing degradation over time in responsiveness, spoken content quality, and voice consistency. To mitigate this degradation, we propose a self-distillation-based training framework for lightweight LoRA adaptation that improves long-session stability with a small amount of additional training. We further introduce a two-resolution context (TRC) architecture that preserves recent interactions in full detail while compressing older interaction history into key-value representations. We evaluate our methods on three models with distinct architectures, assessing long-session stability, information retention, and computational efficiency. Across all three models, we show that LoRA adaptation mitigates performance degradation over ten-minute sessions, while adding TRC extends these gains beyond the training session length and reduces KV-cache growth by more than 90%.
