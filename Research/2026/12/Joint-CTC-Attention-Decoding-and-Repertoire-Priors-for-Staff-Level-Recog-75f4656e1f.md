---
title: "Joint CTC/Attention Decoding and Repertoire Priors for Staff-Level Recognition of Medieval Plainchant"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 72
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.38029"
tags: ["素歌识别", "CTC解码", "旋律先验"]
---

# Joint CTC/Attention Decoding and Repertoire Priors for Staff-Level Recognition of Medieval Plainchant

研究素歌谱表级识别，CTC与注意力联合解码并用旋律先验重打分，token错误率从7.10%降至5.65%。

[阅读原文](https://arxiv.org/abs/2611.38029)

## 内容

arXiv:2611.38029v1 Announce Type: new
Abstract: We study a staff-level recogniser for medieval plainchant that transcribes staff positions and clefs. It combines a convolutional recurrent neural network (CRNN) encoder, a connectionist temporal classification (CTC) head and a Transformer decoder that can be initialised from a melody model trained on the melodies of the Cantus Database; at reading time, completed hypotheses can additionally be rescored with the melody model and with a score against other manuscripts' versions of the same chant. On a fixed, folio-disjoint test set of 3,084 staves, the CTC-only model reaches 7.10 % token error (mean of three seeds); the hybrid with a neutral decoder and joint rescoring reaches 5.84 %, and melody initialisation of the decoder lowers this to 5.65 %. On known manuscripts the repertoire priors make no measurable difference. In leave-one-source-out folds for three early manuscripts, both priors together lower the melody error by 1.10 to 3.67 percentage points in each of three seeds, mostly by changing the initial clef. In the examined samples of changed clefs, image judgments confirm 41 corrections against 2 errors in the two earliest held-out manuscripts, while on known manuscripts the priors caused more clef errors than they corrected (9 against 5). We therefore propose source familiarity as a deployment heuristic for clef changes. On the same staves and with the same metric, we did not detect a difference from a fine-tuned vision-language model of about one billion parameters on known manuscripts; on five unseen manuscripts the vision-language model is ahead (1.31 % against a CRNN seed mean of 1.82 % pitch-position error; interval for seed 0 -1.03 to +0.06 points).
