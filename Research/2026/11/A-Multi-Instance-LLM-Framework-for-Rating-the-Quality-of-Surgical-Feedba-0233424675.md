---
title: "A Multi-Instance LLM Framework for Rating the Quality of Surgical Feedback"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 76
published: "2026-11-03T13:00:00+08:00"
link: "https://arxiv.org/abs/2605.25440"
tags: ["手术反馈评分", "多实例提示", "LLM评审"]
---

# A Multi-Instance LLM Framework for Rating the Quality of Surgical Feedback

两阶段LLM框架自动发现可解释反馈质量准则并为手术反馈打分，在4.2千条实例上预测效果优于内容类框架。

[阅读原文](https://arxiv.org/abs/2605.25440)

## 内容

arXiv:2605.25440v2 Announce Type: replace-cross
Abstract: Verbal feedback delivered by attending surgeons in the operating room plays a critical formative role in resident trainee skill acquisition. Yet, assessing the quality of trainer feedback and its effectiveness in influencing trainee behavior during live surgery remains a challenge. Prior studies assessed feedback content relying on extensive manual annotation by expert human raters and focused on developing broad taxonomies that overlook the qualitative aspects of feedback delivery such as clarity or urgency. Limited existing automated methods, including keyword analysis and topic modeling, also fail to capture these nuanced aspects. We introduce a two-stage LLM-based framework that discovers interpretable feedback quality criteria grounded in the context of surgical training. Our method uses multi-instance prompting via repeated independent sampling of candidate criteria followed by consolidation, and surgical domain knowledge injection to discover a small set of human interpretable scoring criteria (e.g., Encouragement, Urgency, Clarity). These criteria are then used to automatically score live surgical feedback via an LLM-as-a-judge approach. Evaluation on 4.2k trainer feedback instances demonstrates that our AI-discovered criteria outperform prior content-based frameworks in predicting feedback effectiveness, including observed trainee behavioral adjustments and trainer approval. This work advances scalable, human-aligned assessment of communication quality in the operating room and provides a foundation for improving surgical teaching practices.
