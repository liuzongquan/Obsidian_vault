---
title: "MATRI: Building and Evaluating a Safety-Aware Multilingual Maternal Health Assistan"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 82
published: "2026-11-30T13:00:00+08:00"
link: "https://arxiv.org/abs/2603.13168"
tags: ["MATRI", "孕产健康助手", "安全分诊"]
---

# MATRI: Building and Evaluating a Safety-Aware Multilingual Maternal Health Assistan

多机构合作构建印度孕产健康聊天机器人MATRI，结合分诊路由与RAG生成，专家分诊基准紧急召回88.5%，试点中用户实质消息量提升1.57倍。

[阅读原文](https://arxiv.org/abs/2603.13168)

## 内容

arXiv:2603.13168v2 Announce Type: replace
Abstract: The ability to provide trustworthy maternal health information using phone-based chatbots can have a significant impact, particularly in low-resource settings where users have low health literacy and limited access to care. However, deploying such systems is technically challenging: user queries are short, underspecified, and code-mixed across languages; answers require region-specific grounding; and partial or missing symptom context makes safe routing decisions difficult. We present MATRI, a maternal-health chatbot for India developed by academic, health-technology, public-health nonprofit, and hospital partners. MATRI combines stage-aware safety triage routing high-risk queries to expert-written templates, hybrid retrieval over curated maternal and newborn health guidelines, and evidence-conditioned LLM generation via RAG. We introduce layered evaluation for high-stakes deployment under limited expert supervision: (i) an expert-curated triage benchmark (N=150) across three language-specific test sets, achieving 88.5% pooled emergency recall and 90.9% precision and assessing missed emergencies versus over-escalation; (ii) a synthetic multi-evidence retrieval benchmark (N=100) with chunk-level evidence labels; (iii) LLM-as-judge evaluation of 781 real user queries using clinician-codesigned criteria; and (iv) clinician review of 59 informational query-response items to calibrate automated evaluation and expert validation of 17 template-routing decisions. In an ongoing randomized WhatsApp pilot, the MATRI arm had 1.57 times as many substantive messages per assigned user over 14 days as the intent-based arm (5.32 vs. 3.59 messages per active user). MATRI messages more often included maternal-health topics and patient-specific context. Trustworthy multilingual medical assistants require defense-in-depth design and complementary component, end-to-end, expert, and deployment evaluation.
