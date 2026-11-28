---
title: "Collective Unconscious Dataset: cross-cultural recurrence records scored by language-family spread"
source: "Hugging Face Forums"
category: "英文社区"
score: 76
published: "2026-11-28T20:51:37+08:00"
link: "https://discuss.huggingface.co/t/collective-unconscious-dataset-cross-cultural-recurrence-records-scored-by-language-family-spread/192774"
tags: ["Collective Unconscious", "跨文化数据集", "探针评测"]
---

# Collective Unconscious Dataset: cross-cultural recurrence records scored by language-family spread

作者发布跨文化重复模式数据集（5886条记录、18288条对话行及探针集），附论文发现标准探针可被语系数目单独解出，匹配探针样本过小难以区分 Qwen 模型与随机。

[阅读原文](https://discuss.huggingface.co/t/collective-unconscious-dataset-cross-cultural-recurrence-records-scored-by-language-family-spread/192774)

## 内容

I released a dataset of patterns that recur across unrelated human groups. A record is a pattern, never a single text. Its weight comes from how many independent language families support it and how evenly they spread over the six macroareas, not from how many documents mention it.

What is in it:

* 5,886 pattern records in 5 configs: colexifications (3,986), mythic figures (28), song functions (10), proverbs (392), social norms (1,470)
* 18,288 templated chat rows and 656 yes/no probe rows, with a train/test split
* Score: `S = (1 - exp(-F/10)) * H`, with F the number of language families and H the normalized entropy over macroareas
* Every row keeps its source license; the release as a whole is CC BY-SA 4.0, the code Apache-2.0

What the paper finds, plainly:

* The standard probes are solved by the family count alone (AUROC 1.00). They test lookup, not understanding.
* The matched probes remove that shortcut, but they are too small to separate the two tested Qwen models from chance (minimum detectable AUROC 0.73).
* The tiers move with the constants: 0 of the 861 “widespread” records keep their tier across the sensitivity grid. Use the score, not the tier label.

Dataset: [PoCLabs/collective-unconscious · Datasets at Hugging Face](https://huggingface.co/datasets/PoCLabs/collective-unconscious)  
Paper, data and code (Zenodo): [Collective Unconscious Dataset | Zenodo](https://doi.org/10.5281/zenodo.24623433)

Feedback on the family grouping, the score, or sources I missed is welcome.

1 post - 1 participant

[Read full topic](https://discuss.huggingface.co/t/collective-unconscious-dataset-cross-cultural-recurrence-records-scored-by-language-family-spread/192774)
