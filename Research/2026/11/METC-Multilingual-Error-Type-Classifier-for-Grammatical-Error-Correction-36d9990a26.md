---
title: "METC: Multilingual Error Type Classifier for Grammatical Error Correction"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 79
published: "2026-11-30T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.36312"
tags: ["METC", "语法纠错", "错误类型标注"]
---

# METC: Multilingual Error Type Classifier for Grammatical Error Correction

发布多语错误类型标注系统METC，用共享编辑抽取器、多语token分类器与42类标签体系替代语言特定工具。

[阅读原文](https://arxiv.org/abs/2611.36312)

## 内容

arXiv:2611.36312v1 Announce Type: new
Abstract: Error-type annotation assigns a category to each grammatical error correction edit. Existing ERRANT-style systems rely on language-specific linguistic tools and rules, making extension to new languages difficult. We introduce and release METC, a multilingual error-type annotation system that combines a shared edit extractor, a multilingual token classifier, and a shared 42-label taxonomy without requiring language-specific linguistic pipelines. We introduce two complementary protocols to evaluate METC in six languages: (a) reference matching measures how closely a system reproduces a corpus's chosen taxonomy; and (b) LLM acceptability judging evaluates whether each system's own label describes its edit, enabling direct comparison across incompatible taxonomies. Direct acceptability judging places METC first among the published systems in most evaluated languages and among the best in all of them. System-blind human studies in English and German validate the LLM evaluation, with LLM-human label agreement comparable to inter-annotator agreement. METC therefore provides a strong shared alternative to language-specific error-type annotation pipelines.
