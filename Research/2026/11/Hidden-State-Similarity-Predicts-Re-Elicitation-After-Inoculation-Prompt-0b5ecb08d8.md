---
title: "Hidden-State Similarity Predicts Re-Elicitation After Inoculation Prompting"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 76
published: "2026-11-18T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.23096"
tags: ["接种提示", "激活相似度", "涌现失配"]
---

# Hidden-State Similarity Predicts Re-Elicitation After Inoculation Prompting

发现评估提示能否重新触发被抑制行为，更多取决于激活状态相似性而非文本相似性。

[阅读原文](https://arxiv.org/abs/2611.23096)

## 内容

arXiv:2611.23096v1 Announce Type: new
Abstract: Fine-tuning on narrow harmful tasks can cause emergent misalignment, where models generalize harmful behavior beyond the training distribution. Inoculation prompting can reduce this effect by explicitly eliciting the undesired behavior during training, but recent work shows that the behavior can reappear when evaluation prompts contain cues from the training context. We study what makes such prompts effective triggers. We find that, surprisingly, textual similarity to the inoculation prompt is an incomplete predictor. Instead, prompts are more likely to re-elicit suppressed behavior when they induce activation states similar to those produced by the inoculation context. These findings advance our understanding of how inoculation prompting modulates conditional misalignment, and suggest that activation space analysis can help identify when suppressed behaviors remain accessible under eval-time prompts.
