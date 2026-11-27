---
title: "Two healthcare information datasets: 225 AI-rater measurements and a bilingual editorial corpus"
source: "Hugging Face Forums"
category: "英文社区"
score: 73
published: "2026-11-28T04:05:08+08:00"
link: "https://discuss.huggingface.co/t/two-healthcare-information-datasets-225-ai-rater-measurements-and-a-bilingual-editorial-corpus/192741"
tags: ["医疗数据集", "AI评分", "Hugging Face"]
---

# Two healthcare information datasets: 225 AI-rater measurements and a bilingual editorial corpus

Marketing Doctors 在 Hugging Face 发布两个医疗信息数据集：含 225 项 AI 评分记录的患者检索研究补充数据和英语、西班牙语双语编辑语料。

[阅读原文](https://discuss.huggingface.co/t/two-healthcare-information-datasets-225-ai-rater-measurements-and-a-bilingual-editorial-corpus/192741)

## 内容

We’ve published two small datasets from Marketing Doctors on Hugging Face.

**[Patient Discovery Study #1 research supplement](https://huggingface.co/datasets/MarketingDrs/mdrs-patient-discovery-study-1)** contains the study text, 25 researcher-prepared questions, archived search scores and all 225 AI-rater measurements for 75 answers. It includes scoring rubrics, agreement measures and documented corrections, with original CSV files alongside JSONL tables.

The study explores differences between AI answers and search results in healthcare information discovery. Its scores measure performance against the study rubric, not medical accuracy or patient outcomes. Search and AI were evaluated under unequal conditions. Complete chatbot answers, model rationales and the underlying community-source corpus are excluded.

**[English and Spanish editorial corpus](https://huggingface.co/datasets/MarketingDrs/mdrs-editorial-corpus)** contains 22 healthcare-marketing articles: 12 English and 10 Spanish. Records preserve canonical source URLs, citations, available dates and material-change notices. The study is packaged separately.

Both datasets load without authentication:

```
from datasets import load_dataset

questions = load_dataset(
    "MarketingDrs/mdrs-patient-discovery-study-1",
    "questions_and_search_scores",
    split="data",
)

articles = load_dataset(
    "MarketingDrs/mdrs-editorial-corpus",
    "articles",
    split="train",
)
```

Marketing Doctors, LLC permits covered material to be used for AI development and training, including commercial, proprietary, open-source and open-weight models, under the accompanying custom license. Qualifying dataset redistribution is permitted subject to its conditions. Ordinary article republication remains restricted, and client, third-party and personal-material exclusions remain in place.

Disclosure: Marketing Doctors is a commercial healthcare-marketing business. Eric L. Clark authored the study with Chispa as an AI research and analysis collaborator; the study documents the other AI contributions.

We welcome feedback on the documentation, table structure and potential research uses. These datasets do not claim clinical validation or complete replication of the original collection.

1 post - 1 participant

[Read full topic](https://discuss.huggingface.co/t/two-healthcare-information-datasets-225-ai-rater-measurements-and-a-bilingual-editorial-corpus/192741)
