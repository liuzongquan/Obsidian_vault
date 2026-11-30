---
title: "Wait, Which Look Should Multimodal Reasoning Models Believe?"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 82
published: "2026-11-30T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.37695"
tags: ["PINC", "多模态推理", "冲突线索"]
---

# Wait, Which Look Should Multimodal Reasoning Models Believe?

发现多模态推理模型冲突时更信最近视觉线索，提出PINC检测冲突并继续推理修正答案。

[阅读原文](https://arxiv.org/abs/2611.37695)

## 内容

arXiv:2611.37695v1 Announce Type: new
Abstract: Multimodal reasoning models generate a reasoning trace before the final answer, and frequently look at the image again within this trace. However, later looks are no more accurate than earlier ones. The visual clues from different looks can even contradict each other. For the same image and question, the model states one clue after an early look and a conflicting clue after a later look. When the clues conflict, which look does the model believe? The final answer follows the most recent clue, even when an earlier clue is correct. Telling the model that its clues conflict, without saying which one is correct, reduces the effect of a wrong later clue and improves accuracy substantially. This finding motivates PINC. After the model completes its reasoning, PINC holds back the final answer and inspects the reasoning trace for conflicting clues. If it finds a conflict, PINC notifies the model, which continues the reasoning to a new answer. PINC detects conflicts from the text of the trace alone, so its detector is trained entirely on synthetic text traces. PINC improves accuracy on samples with conflicting clues and on the remaining samples, without modifying the original model.
