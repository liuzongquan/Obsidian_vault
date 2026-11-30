---
title: "Say Less, Hallucinate Less? Diagnosing and Restoring Object Coverage in Preference-Optimized Vision-Language Models"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 79
published: "2026-11-30T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.23179"
tags: ["偏好优化", "目标幻觉", "EOS偏置"]
---

# Say Less, Hallucinate Less? Diagnosing and Restoring Object Coverage in Preference-Optimized Vision-Language Models

分析LLaVA偏好优化检查点发现其命名目标类别更少，正EOS偏置可复现58%-86%的幻觉改善，并提出免训练的基础引导类别恢复方法。

[阅读原文](https://arxiv.org/abs/2611.23179)

## 内容

arXiv:2611.23179v2 Announce Type: replace-cross
Abstract: Preference optimization (PO) is widely used to reduce object hallucination in large vision-language models. We study four public PO checkpoints of LLaVA-1.5-7B. They name fewer object categories than the base model, and their lower hallucination rates bring no significant gain in set-level object F1 on CHAIR. We therefore ask how much of the PO gain the base model can reproduce by stopping earlier. A positive end-of-sequence (EOS) logit bias brings the base model to the recall of each PO model, and this early stopping alone reproduces 58 to 86 percent of the CHAIRi gain of three checkpoints on two disjoint COCO sets. For these three checkpoints on CHAIR-500, matching the caption length with the same EOS bias reproduces only 0 to 22 percent. In the reverse direction, a negative EOS bias under greedy decoding recovers only 2 to 9 percent of the lost CHAIR recall of these checkpoints, and 94 to 96 percent of the added object mentions repeat categories that the caption already names. The base caption of the same image still names about half of the missed CHAIR categories. We therefore propose base-guided object-category restoration, which appends high-confidence base-only categories to the PO caption without training. With thresholds fixed on a development set, it brings three checkpoints within one point of the base recall on a held-out COCO set with a lower distinct-object hallucination rate than the base model. At matched recall, its hallucination rate is also lower than the base stopping curve for RLAIF-V near the base recall and for RLAIF-V and CHAIR-DPO at an intermediate recall. We will release the code of the recall-controlled evaluation.
