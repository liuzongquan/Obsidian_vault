---
title: "GPTKB Studio: Building Disambiguated Knowledge Bases from Any Language Model, on Any Topic, On the Fly"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 79
published: "2026-11-30T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.36191"
tags: ["GPTKB Studio", "知识库构建", "实体消歧"]
---

# GPTKB Studio: Building Disambiguated Knowledge Bases from Any Language Model, on Any Topic, On the Fly

开源交互式Web系统GPTKB Studio，可就任意主题从任意LLM在线物化带消歧的可审计知识库。

[阅读原文](https://arxiv.org/abs/2611.36191)

## 内容

arXiv:2611.36191v1 Announce Type: new
Abstract: Knowledge materialization shifts the study of LLM knowledge from answering predefined benchmark questions to systematically extracting entire knowledge bases (KBs). Yet, existing approaches have largely confined materialization to offline processes, making KBs available only as precomputed artifacts. We present GPTKB Studio, an open-source, interactive web system for knowledge materialization. Users can configure materializations in their browser, specifying an OpenAI-compatible endpoint, topic, seed entity, language, prompts, stopping criteria, and separate models for each phase. They can monitor progress in real time, explore the resulting KB as interlinked HTML pages, or download it as a SQL database. The backend inherits the on-the-fly disambiguation pipeline of GPTKB 2.0 (Hu et al., 2026b), producing canonicalized entities, relations, and classes with fully auditable disambiguation decisions. We evaluate speed, scalability, and domain-specific disambiguation accuracy, demonstrating that GPTKB Studio can rapidly construct large, accurately disambiguated, domain-specific KBs. The system is available at https://gptkbstudio.scads.ai/, with source code at https://github.com/Knowledge-aware-AI/GPTKB-Studio.
