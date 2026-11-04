---
title: "HERIT: Enabling Global Access to Hanja-to-English Historical Translation by Mitigating Temporal Bias"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 76
published: "2026-11-04T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.04949"
tags: ["HERIT", "汉韩古文翻译", "检索增强"]
---

# HERIT: Enabling Global Access to Hanja-to-English Historical Translation by Mitigating Temporal Bias

用RAG从汉韩语料生成伪标签数据做领域适配，缓解历史文献翻译的稀缺与时代偏差，人工评估优于基线。

[阅读原文](https://arxiv.org/abs/2611.04949)

## 内容

arXiv:2611.04949v1 Announce Type: new
Abstract: Historical archives are invaluable for multidisciplinary research but remain inaccessible globally due to severe language barriers. While manual translation is prohibitively expensive and time-consuming, simply applying existing machine translation models is inadequate due to unique linguistic nuances and the temporal bias inherent in scarce human-labeled corpora. To address these challenges, we propose HERIT, a systematic domain-adaptation pipeline that leverages retrieval-augmented generation (RAG) to generate high-quality pseudo-labeled data from abundant Hanja-Korean corpora. This approach substantially expands the training dataset, mitigating both data scarcity and temporal overfitting across different historical periods. Extensive automated and human evaluations demonstrate that HERIT consistently outperforms baselines. Finally, we translate previously untranslated portions of the archives using our model, thereby enabling global access to these resources for researchers.
