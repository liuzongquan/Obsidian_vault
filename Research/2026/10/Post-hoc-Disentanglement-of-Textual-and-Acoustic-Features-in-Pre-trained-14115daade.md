---
title: "Post-hoc Disentanglement of Textual and Acoustic Features in Pre-trained Speech Encoders"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 72
published: "2026-10-20T12:00:00+08:00"
link: "https://arxiv.org/abs/2410.03037"
tags: ["语音编码器", "信息瓶颈", "特征解耦"]
---

# Post-hoc Disentanglement of Textual and Acoustic Features in Pre-trained Speech Encoders

基于信息瓶颈对预训练语音编码器表示做后验解耦，量化各层文本与声学特征对下游任务的贡献。

[阅读原文](https://arxiv.org/abs/2410.03037)

## 内容

arXiv:2410.03037v2 Announce Type: replace
Abstract: Pre-trained speech models build entangled internal representations, which capture a variety of features (e.g., pitch, loudness, syntax, or semantics of an utterance) in a distributed encoding. This entanglement makes it difficult to track how such representations rely on textual versus acoustic information when used in downstream applications, limiting their interpretability and transparency. In this paper, we explore an approach to post-hoc disentanglement that builds on the Information Bottleneck principle. We take representations from pre-trained speech encoders as input, and separate them into two distinct components in a cascaded fashion: first we learn a vector encoding content (i.e., what can be transcribed as text), and nothing else; second, we learn a vector encoding all complementary acoustic features relevant to a target task. We apply and evaluate our proposed setup to emotion recognition and speaker identification target tasks, quantifying the relative contribution of textual and acoustic features at each model layer. Finally, we use the approach for disentangled feature attribution as it allows us to identify the most salient speech frames from both the textual and acoustic perspectives.
