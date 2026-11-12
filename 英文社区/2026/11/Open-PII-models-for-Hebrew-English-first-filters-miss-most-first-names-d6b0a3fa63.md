---
title: "Open PII models for Hebrew: English-first filters miss most first names"
source: "Hugging Face Forums"
category: "英文社区"
score: 60
published: "2026-11-12T18:31:47+08:00"
link: "https://discuss.huggingface.co/t/open-pii-models-for-hebrew-english-first-filters-miss-most-first-names/191772"
tags: ["Seter", "PII脱敏", "希伯来语"]
---

# Open PII models for Hebrew: English-first filters miss most first names

作者称现有PII过滤器对希伯来语人名识别弱，开源Seter在同组测试中命中88%，希伯来语F1为0.904。

[阅读原文](https://discuss.huggingface.co/t/open-pii-models-for-hebrew-english-first-filters-miss-most-first-names/191772)

## 内容

English-first PII filters miss most Hebrew first names.

I send Hebrew legal material to LLMs, so redaction has to work before anything leaves the building. Off-the-shelf tools did not hold up. On a synthetic set of standalone Hebrew first names, openai/privacy-filter caught 14% and GLiNER 33%. Names that also function as ordinary words (שחר, אור, נועה) are where they fail most.

I trained Seter, an open (MIT) PII model for Hebrew, Arabic and English. It catches 88% on the same set, with lenient char-F1 of 0.904 on Hebrew, 0.917 on Arabic and 0.878 on English, and it runs fully in the browser via ONNX.

Demo: [Seter — Hebrew/Arabic PII redaction - a Hugging Face Space by yinonov](https://huggingface.co/spaces/yinonov/seter-demo)  
Model: [shoresh-labs/seter-pii-he-ar · Hugging Face](https://huggingface.co/shoresh-labs/seter-pii-he-ar)

Failure cases from real-world Hebrew text are the most useful thing you could send back.

1 post - 1 participant

[Read full topic](https://discuss.huggingface.co/t/open-pii-models-for-hebrew-english-first-filters-miss-most-first-names/191772)
