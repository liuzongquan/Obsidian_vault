---
title: "Freedream-1B-Instruct-V2 published"
source: "Hugging Face Forums"
category: "英文社区"
score: 70
published: "2026-11-28T22:20:05+08:00"
link: "https://discuss.huggingface.co/t/freedream-1b-instruct-v2-published/192776"
tags: ["Freedream-1B", "指令微调", "基准评测"]
---

# Freedream-1B-Instruct-V2 published

学生开发者发布 Freedream-1B-Instruct-V2，基于50B token底座微调，给出 ARC、GSM8K 等基准数据。

[阅读原文](https://discuss.huggingface.co/t/freedream-1b-instruct-v2-published/192776)

## 内容

Hello, my name is Digilidaahz, a grade 8 student in China, so I am now still training my Freedream-1B model since the release of V1.

The model Freedream-1B-Instruct-V2 is a new version of Freedream 1B that is finetuned from the base model Freedream\_1B-50B-tokens-seen, it has a better ability of arithmatic than the previous v2 preview, also a lower perplexity on code. This model included the and ability in sft, making it have simple, easy reasoning skill before asnwering. Limitations are still on advance maths and real coding ability, this will be optimistically solved in Freedream-1B-Instruct-V3 that will be trained on a 100B tokens base.

Here is the benchmark:

| Benchmark | Metric | V1 | V1.1 | **V2 (Preview)** | **V2** | Llama-3.2-1B (Reference) |
| --- | --- | --- | --- | --- | --- | --- |
| **ARC-Challenge** | acc\_norm | 29.69% | 30.46% | **30.63%** | **30.12%** | ~59.4% |
| **HellaSwag** | acc\_norm | 45.82% | 45.68% | **45.93%** | **45.50%** | ~59.0% |
| **PIQA** | acc | 68.38% | 68.55% | **67.95%** | **68.23%** | ~74.0% |
| **WinoGrande** | acc | 52.64% | 53.27% | **53.67%** | **53.91%** | ~59.0% |
| **Wikitext-2** | word\_ppl | ~26.45 | 26.31 | **25.94** | **25.93** | ~11.8 |
| **GSM8K** | exact match | N/A | N/A | **0.5%** | **1.0%** | ~44.4% |
| **Arithmetic (mixed-digit)** | exact match | N/A | N/A | **1.0%** | **24.0%** | N/A |
| **HumanEval** | pass@1 | N/A | N/A | N/A | **N/A** | ~24.4% |
| **Code perplexity** | token\_ppl (HumanEval solutions) | N/A | N/A | **4.82** | **2.97** | N/A |
|  |  |  |  |  |  |  |

Additionally, special thatks to [@John6666](https://discuss.huggingface.co/u/john6666) who contributes to finding and testing the space problem in tokenizer decoding, this is partially fixed within the chat\_v2.py code.

Thank you for reading, any techinical approach will be appreciated, have a good day.

1 post - 1 participant

[Read full topic](https://discuss.huggingface.co/t/freedream-1b-instruct-v2-published/192776)
