---
title: "SciEGQA: A Dataset for Scientific Evidence-Grounded Question Answering and Reasoning"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 76
published: "2026-11-17T13:00:00+08:00"
link: "https://arxiv.org/abs/2511.15090"
tags: ["SciEGQA", "科学文档问答", "证据定位"]
---

# SciEGQA: A Dataset for Scientific Evidence-Grounded Question Answering and Reasoning

SciEGQA标注文档证据区域，含1623人工问答与3万余自动样本，提升VLM证据定位能力。

[阅读原文](https://arxiv.org/abs/2511.15090)

## 内容

arXiv:2511.15090v3 Announce Type: replace-cross
Abstract: Scientific documents contain complex multimodal structures, which makes evidence localization and scientific reasoning in Document Visual Question Answering particularly challenging. However, most existing benchmarks evaluate models only at the page level without explicitly annotating the evidence regions that support the answer, which limits both interpretability and the reliability of evaluation. To address this limitation, we introduce SciEGQA, a scientific document question answering and reasoning dataset with semantic evidence grounding, where supporting evidence is represented as semantically coherent document regions annotated with bounding boxes. SciEGQA consists of two components: a \*\*human-annotated fine-grained benchmark\*\* containing 1,623 high-quality question--answer pairs, and a \*\*large-scale automatically constructed training set\*\* with over 30K QA pairs generated through an automated data construction pipeline. Extensive experiments on a wide range of Vision-Language Models (VLMs) show that existing models still struggle with evidence localization and evidence-based question answering in scientific documents. Training on the proposed dataset significantly improves the scientific reasoning capabilities of VLMs. The project page is available at https://yuwenhan07.github.io/SciEGQA-project/.
