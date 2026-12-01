---
title: "Bridging MITRE ATT&CK and OSC&R: A Sentence-Level Cyber Threat Intelligence Classification Study"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 72
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.39752"
tags: ["CTI分类", "MITRE ATT&CK", "OSC&R"]
---

# Bridging MITRE ATT&CK and OSC&R: A Sentence-Level Cyber Threat Intelligence Classification Study

构建2254条CTI句子语料，比较多种模型在ATT&CK与OSC&R框架下的分类效果。

[阅读原文](https://arxiv.org/abs/2611.39752)

## 内容

arXiv:2611.39752v1 Announce Type: new
Abstract: Cyber Threat Intelligence (CTI) reports describe attacker behavior in natural language, which analysts map to frameworks such as MITRE ATT&CK. ATT&CK covers a broad range of cyberattacks and describes supply chain compromise at a coarse level, whereas the Open Software Supply Chain Attack Reference (OSC&R) provides a fine-grained classification focused on software supply chain attacks. We found no prior study that classifies CTI sentences across both frameworks. We address this gap by annotating sentence-level segments as ATTCK, OSCR, BOTH, or NON-ATTACK, assigning applicable technique identifiers, and evaluating models on these tasks. We built a corpus of 2,254 sentence-level segments from 20 CTI reports, held out 4 reports (451 segments) as a test set, and performed 4-fold cross-validation on the remaining 16 reports(1,803 segments), keeping segments from each report together. We compared a majority-class baseline, a TF-IDF linear SVM, three CTI-BERT models (single-head, multi-task, and two-stage), and a QLoRA-adapted Qwen2.5-7B-Instruct model. The two-stage CTI-BERT model achieved the highest average macro-F1 score on the held-out test set at 0.6392, whereas the TF-IDF model scored 0.4846 and the QLoRA model scored 0.1985. For technique identification, the multi-task model achieved macro-F1 scores of 0.0146 (ATT&CK) and 0.0174 (OSC&R), and micro-F1 scores of 0.0215 and 0.0212, respectively. The multi-task model most often made errors by classifying BOTH segments as ATTCK only.
