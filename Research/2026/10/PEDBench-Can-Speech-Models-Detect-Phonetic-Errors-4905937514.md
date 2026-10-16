---
title: "PEDBench: Can Speech Models Detect Phonetic Errors?"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 81
published: "2026-10-16T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.20830"
tags: ["PEDBench", "音素错误检测", "语音模型"]
---

# PEDBench: Can Speech Models Detect Phonetic Errors?

发布首个音素错误检测基准PEDBench，评测13个语音模型发现即使在受控语音下也难可靠检出音素级错误。

[阅读原文](https://arxiv.org/abs/2610.20830)

## 内容

arXiv:2610.20830v1 Announce Type: new
Abstract: Phonetic error detection (PED) aims to identify phoneme-level substitutions, deletions, and insertions and is essential for educational and clinical speech assessment and intervention. Despite recent advances in speech models for phoneme recognition, their ability to reliably detect fine-grained phonetic errors remains unclear because of a lack of high-quality evaluation data. To address this gap, we introduce PEDBench, the first PED benchmark spanning a continuum from natural to controlled speech. It comprises real-world recordings of spoken errors made by children (N=334), scripted error productions by human actors (N=1,188), and synthetic error productions generated using phone-conditioned text-to-speech (N=1,083). All phonetic annotations were transcribed and verified by two phonetically trained annotators. Our evaluation of 13 state-of-the-art speech models shows that they fail to reliably detect phonetic errors, even under controlled conditions with acted and synthetic speech, where acoustic variability is reduced. The models also exhibit low precision, frequently misclassifying correctly pronounced phonemes as errors. Our speech-language models, fine-tuned on synthetic data, outperform commercial and open-source baselines on word-level PED, although a sim-to-real domain gap remains. We plan to publicly release our code and recipes, along with our acted and synthetic datasets, to support the development of more accurate PED systems.
