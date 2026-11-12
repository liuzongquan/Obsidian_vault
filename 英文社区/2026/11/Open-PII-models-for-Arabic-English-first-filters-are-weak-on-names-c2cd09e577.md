---
title: "Open PII models for Arabic: English-first filters are weak on names"
source: "Hugging Face Forums"
category: "英文社区"
score: 60
published: "2026-11-12T18:32:57+08:00"
link: "https://discuss.huggingface.co/t/open-pii-models-for-arabic-english-first-filters-are-weak-on-names/191773"
tags: ["Seter", "PII脱敏", "阿拉伯语"]
---

# Open PII models for Arabic: English-first filters are weak on names

作者开源MIT许可多语PII模型Seter，阿拉伯语宽松字符F1为0.917，支持浏览器ONNX推理。

[阅读原文](https://discuss.huggingface.co/t/open-pii-models-for-arabic-english-first-filters-are-weak-on-names/191773)

## 内容

English-first PII filters are weak on Arabic names, including standalone first names and kunyas.

I ran into this while redacting text before sending it to an LLM. Off-the-shelf tools did not hold up on Semitic names more generally. On a synthetic set of standalone Hebrew first names (a close stress test for the same class of errors), openai/privacy-filter caught 14% and GLiNER 33%.

I trained Seter, an open (MIT) PII model for Arabic, Hebrew and English. Lenient char-F1 is 0.917 on Arabic, 0.904 on Hebrew and 0.878 on English. On that same first-name set it catches 88%. It runs fully in the browser via ONNX.

Demo: [Seter — Hebrew/Arabic PII redaction - a Hugging Face Space by yinonov](https://huggingface.co/spaces/yinonov/seter-demo)  
Model: [shoresh-labs/seter-pii-he-ar · Hugging Face](https://huggingface.co/shoresh-labs/seter-pii-he-ar)

Failure cases from real-world Arabic text are the most useful thing you could send back.

1 post - 1 participant

[Read full topic](https://discuss.huggingface.co/t/open-pii-models-for-arabic-english-first-filters-are-weak-on-names/191773)
