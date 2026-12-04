---
title: "FonBench: A Tone-Aware Benchmark for Fongbe Speech Recognition"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 78
published: "2026-12-04T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.04743"
tags: ["FonBench", "丰语语音识别", "声调"]
---

# FonBench: A Tone-Aware Benchmark for Fongbe Speech Recognition

发布丰语语音识别公开榜单，评测87个配置，最佳WER 13.59%，发现数据远重于架构且声调是分水岭。

[阅读原文](https://arxiv.org/abs/2612.04743)

## 内容

arXiv:2612.04743v1 Announce Type: cross
Abstract: Fongbe (Fon) now has dozens of public speech recognition checkpoints, but until now there was no shared way to compare them. We present FonBench, an open leaderboard that ranks 87 system configurations from 69 model repositories, spanning nine architecture families, CTC and encoder-decoder decoders, and system combination, on a private test set of 6,382 utterances (13.97 h, 60 speakers) disjoint from the training data in clips, speakers and sentences. Fon writes lexical tone with diacritics, so every system is scored with and without tones. Three findings stand out. (i) There is a 40-point gap: the best system reaches 13.59% WER, the best system not trained on the JML corpus 54.10%. (ii) Data matters far more than architecture or size. Under a common recipe, four 0.6-1B-parameter encoders, CTC and encoder-decoder alike, lie within 0.71 WER points of each other, while the same backbones lose 38 to 65 points without in-domain Fon training. Within one model family spanning 300M to 7B parameters, size is unrelated to accuracy ($\rho = -0.05$). (iii) Tone separates the systems. A tone-free control system shows that about 54% of Fon words carry a tone mark. JML-trained systems get about 90% of these tones right, the best general-purpose multilingual models 45 to 70%, and 14 of the 18 community models we could assess get essentially none. A tonal 4-gram LM and ROVER combination each add 1 to 2 points on top. Submission requires no account, model revisions are pinned, and the scoring code is shared.
