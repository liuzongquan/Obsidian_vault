---
title: "Measuring Answer-Gate Selection in Multimodal Self-Training: Held-Out Accuracy on Generated Counting Tasks"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 78
published: "2026-11-30T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.35051"
tags: ["答案门控", "多模态自训练", "InternVL"]
---

# Measuring Answer-Gate Selection in Multimodal Self-Training: Held-Out Accuracy on Generated Counting Tasks

在程序生成的计数任务上比较六种答案准入规则，发现门控质量与更新效用需分开测量，InternVL 2B较自检高6.6%。

[阅读原文](https://arxiv.org/abs/2611.35051)

## 内容

arXiv:2611.35051v1 Announce Type: cross
Abstract: Model-generated answers can expand multimodal training data but can also turn wrong answers into supervision. A gate is a complete rule for deciding which candidates enter an update; a checker is one model-based component of that rule. A gate can reject wrong answers while changing which examples enter training, so gate quality and update utility are separate measurements. We study this measurement problem by comparing six binary admission rules under a fixed proposer, learner, update recipe, one-epoch schedule, and 48-example budget on two program-generated counting tasks. Four fixed checkpoints score candidates; the three primary rules use five ranking seeds and three fitted seeds per set, while controls use the original ranking seed. Across five rankings of the three primary rules, the signed mean held-out-accuracy difference (InternVL 2B minus Self-check) was +6.6% on shape (descriptive range +2.2% to +12.3%) and +1.5% on color (range -2.1% to +8.1%). The corresponding Random minus Self-check differences were +2.3% on shape and -0.6% on color. These ranges summarize the five ranking-seed results. In an original-seed diagnostic with three fitted updates per target, replacing proposer targets with program targets yielded signed mean held-out-accuracy differences of +18.4% on shape and +8.6% on color for Self-check. The results show why answer admission, selected-target precision, and downstream update utility should be measured separately.
