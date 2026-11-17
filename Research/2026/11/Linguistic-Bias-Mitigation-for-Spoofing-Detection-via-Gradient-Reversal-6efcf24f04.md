---
title: "Linguistic Bias Mitigation for Spoofing Detection via Gradient Reversal and A Variational Information Bottleneck"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 73
published: "2026-11-17T13:00:00+08:00"
link: "https://arxiv.org/abs/2606.31411"
tags: ["语音防伪", "梯度反转", "信息瓶颈"]
---

# Linguistic Bias Mitigation for Spoofing Detection via Gradient Reversal and A Variational Information Bottleneck

用梯度反转加变分信息瓶颈抑制语言线索偏见，九数据集上跨域伪造语音检测EER最多相对降36.2%。

[阅读原文](https://arxiv.org/abs/2606.31411)

## 内容

arXiv:2606.31411v2 Announce Type: replace
Abstract: Rapid advancements in generative speech technology have compromised the reliability of voice biometrics. While current spoofing detectors excel when assessed under in-domain conditions, generalisation to out-of-domain settings is often poor. We show that this can be due to linguistic bias. A reliance on linguistic cues observed in training data can then compromise robustness to cross-data. We propose a linguistic-invariant spoofing detection framework utilizing teacher-student adversarial learning. The linguistic-aware teacher model, pre-trained on linguistic content of an external dataset, guides the student detector via gradient reversal to minimize the linguistic information. To prevent the inadvertent removal of non-linguistic cues, we incorporate a Variational Information Bottleneck to enable suppression of principal cues. Across nine DF Arena datasets, our method achieves up to a 36.2% relative reduction in the EER compare to the baseline.
