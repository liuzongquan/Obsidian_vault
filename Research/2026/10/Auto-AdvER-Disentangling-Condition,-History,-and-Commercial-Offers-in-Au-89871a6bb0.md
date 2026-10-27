---
title: "Auto-AdvER: Disentangling Condition, History, and Commercial Offers in Automotive Advertisements"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 72
published: "2026-10-27T12:00:00+08:00"
link: "https://arxiv.org/abs/2412.05655"
tags: ["Auto-AdvER", "汽车广告", "DeBERTaV3"]
---

# Auto-AdvER: Disentangling Condition, History, and Commercial Offers in Automotive Advertisements

构建汽车广告三标签跨度标注数据集，微调DeBERTaV3的F1最高，LLM精确率高但召回低。

[阅读原文](https://arxiv.org/abs/2412.05655)

## 内容

arXiv:2412.05655v2 Announce Type: replace
Abstract: This paper presents a case study on the development of Auto-AdvER, a specialised span-labelling schema, along with its corresponding dataset for the textual car advertisement domain. Developed with industry needs in mind, Auto-AdvER is designed to enhance text mining analytics in this domain and contributes a linguistically unique sequence-labelling dataset. We introduce a schema consisting of three labels: 'Condition', 'Historic', and 'Sales Options'. We outline the guiding principles for annotation, describe the methodology for schema development, and present the results of an annotation study demonstrating an inter-annotator agreement of 78%. Furthermore, we compare the performance of various models, including transformer encoder models (BERT, DeBERTaV3) and transformer decoder-based open- and closed-source large language models: Llama, Qwen, GPT, and Gemini, as well as conditional random fields. Our results show that a fine-tuned DeBERTaV3 encoder achieves the highest F1-score, followed closely by conditional random fields, while the large language models reach the highest precision but lower recall. We present this work as a stepping stone towards more fine-grained analysis and discuss Auto-AdvER's potential impact on advertisement analytics, pricing, and customer insights. Potential applications include the analysis of market dynamics and data-driven predictive maintenance.
