---
title: "CriticGEC: Learning Diagnostic Feedback for Chinese Grammatical Error Correction"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 81
published: "2026-11-30T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.35440"
tags: ["CriticGEC", "中文语法纠错", "诊断反馈"]
---

# CriticGEC: Learning Diagnostic Feedback for Chinese Grammatical Error Correction

提出诊断式反馈模型CriticGEC，自动构建25万余条评语样本识别欠改、过改、误改，并生成解释性评语。

[阅读原文](https://arxiv.org/abs/2611.35440)

## 内容

arXiv:2611.35440v1 Announce Type: new
Abstract: Chinese grammatical error correction (CGEC) aims to detect and correct errors in Chinese text while preserving the intended meaning. Existing methods primarily produce corrected sentences. However, in educational settings, the goal is not only to provide a correct sentence, but also to diagnose learners' own correction attempts and guide them through further revision. To address this need, we propose CriticGEC, a diagnostic feedback model that examines a candidate correction to identify Undercorrection, Overcorrection and Miscorrection, and generates explanatory natural-language critiques. To train CriticGEC, we automatically construct 253,223 high-quality critique examples from existing CGEC corpora without additional manual annotation. We further introduce two complementary mechanisms for utilizing these critiques. Sequential Revision guides the actor through successive rounds of diagnosis and revision, while Parallel Revision generates multiple critique-guided revisions and retains character-level edits supported by a majority vote. Both mechanisms can be applied separately or combined. Experiments demonstrate improvements across different actors, including Qwen2, Qwen2.5, Qwen3, and a Qwen3-8B actor trained through supervised fine-tuning. With the latter actor and both revision mechanisms, CriticGEC achieves $\text{F}\_{0.5}$ scores of 61.69 on FCGEC-test and 63.16 on NaCGEC-test. By providing diagnostic feedback on attempted corrections, CriticGEC offers a foundation for interactive, learner-oriented revision rather than corrected sentences.
