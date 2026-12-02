---
title: "When Labels Are Not Enough: Diagnosing Multimodal Pragmatic Understanding through Bengali Troll Memes"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 74
published: "2026-12-02T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.01481"
tags: ["BanTrollEx", "孟加拉语模因", "多模态语用"]
---

# When Labels Are Not Enough: Diagnosing Multimodal Pragmatic Understanding through Bengali Troll Memes

发布1200条孟加拉语钓鱼模因诊断基准，十个开源视觉语言模型目标识别macro-F1最高仅0.392。

[阅读原文](https://arxiv.org/abs/2612.01481)

## 内容

arXiv:2612.01481v1 Announce Type: cross
Abstract: Recognizing communicative components in multimodal content does not necessarily entail understanding their intended meaning. We investigate this distinction through Bengali troll memes, whose interpretation requires identifying the target of ridicule, recognizing the trolling mechanism, and relating both to textual and visual evidence. We introduce \textbf{BanTrollEx}, a diagnostic benchmark of 1,200 Bengali troll memes annotated with target categories, trolling mechanisms, and human-written explanations. We evaluate ten open-weight vision--language models (2B--12B parameters) under four configurations that vary the supplied gold categories and required classification outputs, supported by 48,000 individual human ratings. Without gold-label assistance, the highest macro-F1 scores for target and mechanism identification are 0.392 and 0.295, respectively. Joint conditioning increases the mean human rating from 2.97 to 3.26, yet no model achieves a mean rating of 4 out of 5. Mechanism conditioning yields larger average gains than target conditioning. Analysis of selected difficult examples reveals persistent category misapplication and unsupported contextual claims even when both gold categories are supplied. Furthermore, reference-based metrics exhibit discrepancies with human judgments. These findings highlight the limitations of categorical assistance in culturally situated multimodal pragmatic interpretation. We plan to release the dataset, evaluation code, and annotation tool.
