---
title: "SAG-Mem-1.0 Technical Report"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 84
published: "2026-11-25T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.33124"
tags: ["SAG-Mem", "长期记忆", "对话检索"]
---

# SAG-Mem-1.0 Technical Report

提出SAG-Mem保留完整对话块并用词法扩展检索，LoCoMo和LongMemEval得分83.08/80.20。

[阅读原文](https://arxiv.org/abs/2611.33124)

## 内容

arXiv:2611.33124v1 Announce Type: new
Abstract: Long-term conversational memory requires retrieving complementary facts scattered across dialogue sessions, including intermediate evidence with limited similarity to the original question. Existing approaches often rely on derived memory representations or persistent relational structures, introducing construction costs and potentially losing source details. We present SAG-Mem, a conversational memory framework that preserves complete dialogue messages in non-overlapping chunks and discovers complementary evidence through query-time lexical expansion. Memory construction requires no model inference, using a lexical index without LLM-based extraction, summarization, or semantic relation construction. At query time, BM25 retrieves initial candidates, an evidence evaluator identifies useful chunks, and lexical cues from selected evidence guide an additional retrieval round. Retrieved dialogue is further annotated with calendar interpretations of supported relative-time expressions, preserving the original wording and temporal granularity. We also introduce SAG-Mem-Lite, an alternative configuration that replaces evidence scoring with embedding-based candidate scoring, achieving lower operational cost than Full Context and all memory-based baselines across both benchmarks with low query latency. On LoCoMo and LongMemEval, SAG-Mem achieves overall scores of 83.08 and 80.20, respectively, the highest among the evaluated methods on both benchmarks. On LongMemEval, it exceeds the strongest compared baseline by 7.20 points. SAG-Mem-Lite achieves scores of 77.09 and 77.20, respectively. These results support dialogue preservation and evidence-guided retrieval expansion as an effective design for long-term conversational memory.
