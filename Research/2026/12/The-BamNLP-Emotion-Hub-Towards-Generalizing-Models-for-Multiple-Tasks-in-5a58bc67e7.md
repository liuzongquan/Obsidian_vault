---
title: "The BamNLP Emotion Hub: Towards Generalizing Models for Multiple Tasks in Emotion Analysis"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 72
published: "2026-12-02T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.38303"
tags: ["情感分析", "跨语料评测", "Emotion Hub"]
---

# The BamNLP Emotion Hub: Towards Generalizing Models for Multiple Tasks in Emotion Analysis

发布含48个情感语料的BamNLP Emotion Hub，给出跨语料迁移的系统评测与通用模型。

[阅读原文](https://arxiv.org/abs/2611.38303)

## 内容

arXiv:2611.38303v2 Announce Type: replace
Abstract: Emotion analysis in text comprises several tasks, from the classification of emotion categories over valence and arousal regression to appraisal prediction, emotion component detection, and the labeling of experiencers and stimuli. Each of these tasks has been studied on corpora with their own label sets, annotation perspectives, and kinds of text. Models trained on one corpus are rarely evaluated on another. Therefore, practitioners who want to analyse their own texts do not know which model to trust, and researchers do not know which phenomena remain unsolved. To make the current situation more transparent, we present the BamNLP Emotion Hub, a website that brings together 48 emotion corpora (24 of our own and 24 of other groups) in one format, models trained on each corpus and on combinations of corpora, and the evaluation of every model on every corpus. The cross-corpus evaluation shows that models reach a median of 65% of the performance of the model trained on the target corpus when both share the kind of text, but only 53% across kinds of text; valence and arousal transfer well (86-90%), appraisals less so (61-64%). We further contribute a general model, trained jointly on all human-annotated corpora, that predicts categories, valence-arousal, appraisals and emotion components, in two variants: a perspective model, which is told whose emotion is meant, and a no-perspective model, which we use in the case studies. It comes close to the single-corpus models on their own data but drops on texts that no corpus covers. We illustrate the use of the hub with various case studies.
