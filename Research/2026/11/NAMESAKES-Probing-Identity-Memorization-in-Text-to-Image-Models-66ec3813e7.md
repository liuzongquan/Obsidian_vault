---
title: "NAMESAKES: Probing Identity Memorization in Text-to-Image Models"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 82
published: "2026-11-24T13:00:00+08:00"
link: "https://arxiv.org/abs/2606.20155"
tags: ["NAMESAKES", "身份记忆", "文生图隐私"]
---

# NAMESAKES: Probing Identity Memorization in Text-to-Image Models

提出黑盒行为探针与NAMESAKES数据集，区分文生图模型对姓名的记忆与虚构。

[阅读原文](https://arxiv.org/abs/2606.20155)

## 内容

arXiv:2606.20155v3 Announce Type: replace-cross
Abstract: Text-to-image (T2I) models generate realistic likenesses of some individuals when prompted with their names, raising privacy concerns. However, distinguishing whether a generated face is memorized or fabricated currently requires ground-truth photos, access to training data, or white-box access to model internals, limiting applicability. We introduce a fully black-box behavioral probe that distinguishes between memorized and unrecognized names, while requiring no reference photos or prior knowledge of training data. To benchmark this task, we present the NAMESAKES dataset of over one thousand names and faces of public figures spanning a wide range of fame levels, along with perturbed, less famous names. Experiments on state-of-the-art T2I models show that our probe substantially predicts identity memorization and separates memorized from unrecognized names, with further insights into differences across model families.
