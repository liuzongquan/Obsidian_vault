---
title: "Made in Hungary: Comments on the performance of generative language models"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 66
published: "2026-11-24T13:00:00+08:00"
link: "https://arxiv.org/abs/2609.18284"
tags: ["匈牙利语模型", "评测质疑", "Racka-4B"]
---

# Made in Hungary: Comments on the performance of generative language models

评论匈牙利三个生成语言模型项目，指出评测协议可靠性存疑、训练流程不够规范且均未评估灾难性遗忘，Racka-4B表现下降明显。

[阅读原文](https://arxiv.org/abs/2609.18284)

## 内容

arXiv:2609.18284v2 Announce Type: replace
Abstract: In recent years, three initiatives have emerged to develop generative language models in Hungary. The motivation behind them is the same. For Hungarian, no model with the given capability existed, or existing English-centric models offered limited proficiency. A detailed examination of the corresponding studies, however, reveals several methodological limitations. First, the reliability of the evaluation protocols is questionable. Contrary to the findings of Csibi et al. [2026], evaluation under the recommended inference settings shows that Qwen3-4B achieves higher scores than Racka-4B, its Hungarian-adapted version. Data contamination is evident in the work of Yang et al. [2025d] and Szentmih\'alyi et al. [2025], potentially biasing the reported results. Second, the training pipelines fall short of current best practices in corpus curation and data mixture, which risks wasting substantial compute on low-quality data. The lack of controlled ablations prevents reliable assessment of these choices. Third, none of the three papers assessed forgetting or capability loss. Testing the adapted models on a subset of the original benchmarks indicates performance decline in all three cases, especially Racka-4B. These observations emphasize the importance of rigorous experimental design in language model development, given the significant computational and financial costs involved.
