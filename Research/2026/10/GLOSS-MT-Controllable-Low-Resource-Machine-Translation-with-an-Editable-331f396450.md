---
title: "GLOSS-MT: Controllable Low-Resource Machine Translation with an Editable Dictionary"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 79
published: "2026-10-20T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.24730"
tags: ["GLOSS-MT", "低资源翻译", "可编辑词典"]
---

# GLOSS-MT: Controllable Low-Resource Machine Translation with an Editable Dictionary

提出GLOSS-MT用离线词典替换名词短语并一次微调，英译特维语chrF2提升2.85-5.48且换词无需重训。

[阅读原文](https://arxiv.org/abs/2610.24730)

## 内容

arXiv:2610.24730v1 Announce Type: cross
Abstract: Adapting a pretrained machine translation (MT) model to new terminology usually requires new parallel data and another round of fine-tuning, which is costly for low-resource languages. We ask whether controllability can be added to MT, and the fine-tuning burden reduced, without degrading the pretrained model. GLOSS-MT looks up the source's noun phrases in an offline English-Twi dictionary, replaces every phrase found by its Twi translation in place, and fine-tunes a translation model once to translate these mixed inputs. We apply the same data and pipeline to NLLB-200 (600M, 1.3B, 3.3B), OPUS-MT en-tw and TranslateGemma 4B. On a document-level English-to-Asante Twi benchmark (84 documents, four domains), every fine-tune scores above its pretrained base in chrF2 (+2.85 to +5.48), and the three NLLB fine-tunes are the best open systems (50.12-50.80). A direct controllability test on human-translated Bible passages shows that the three fine-tunes tested write 79-97% of the dictionary terms, and that replacing every dictionary entry by a different term changes the output accordingly (70-97% of the new terms appear) with no retraining. We release the models, data and code.
