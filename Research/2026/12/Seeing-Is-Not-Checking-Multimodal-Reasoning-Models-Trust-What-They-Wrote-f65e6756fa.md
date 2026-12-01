---
title: "Seeing Is Not Checking: Multimodal Reasoning Models Trust What They Wrote Over What They See"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 82
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.40756"
tags: ["VLM自检", "虚假视觉陈述", "推理链"]
---

# Seeing Is Not Checking: Multimodal Reasoning Models Trust What They Wrote Over What They See

发现推理VLM更信任自己写下的虚假视觉陈述而非图像，预填一句假话使准确率从94%降至50%。

[阅读原文](https://arxiv.org/abs/2611.40756)

## 内容

arXiv:2611.40756v1 Announce Type: new
Abstract: Reasoning vision-language models (VLMs) write a chain of thought before answering with the image still in context, yet whether they use it to check their own reasoning is under-explored. We pre-fill a single false visual statement at the start of the thinking block, against a content-free control, on 3,000 items spanning natural scenes, charts, and rendered mathematics, and evaluate ten open-weight reasoning VLMs. Models trust what they wrote over what they see: on natural-scene items they solve unaided, a content-free statement preserves 94% accuracy, yet models adopt a false one and recover on only 50%, even on near-certain items, versus 86% when the evidence is text. Recovery depends on the task domain, model size, and the phrasing and placement of the statement: it is higher on charts and rendered mathematics than on natural scenes, improves only partially with model size, and falls further under a first-person phrasing. Moving the same sentence into the user prompt changes models in opposite directions, separating deference to one's own thinking from compliance with user instructions. Mechanistically, adoption is not explained by lost attention: adopting traces still attend to the image yet almost never question the claim while thinking. Decoding-time attention steering fails and check-cue prompting over-corrects true statements, whereas fine-tuning on recovery demonstrations teaches verification that transfers to an unseen framing.
