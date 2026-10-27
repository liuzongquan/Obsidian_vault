---
title: "Role-aware Heuristic Episodic Attention for Conversational LLMs"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 77
published: "2026-10-27T12:00:00+08:00"
link: "https://arxiv.org/abs/2512.06869"
tags: ["REA", "角色感知", "上下文衰减"]
---

# Role-aware Heuristic Episodic Attention for Conversational LLMs

REA按指令与情节分别管理上下文，Long-MT-Bench+评分从6.32升至7.36且延迟降2.91倍。

[阅读原文](https://arxiv.org/abs/2512.06869)

## 内容

arXiv:2512.06869v2 Announce Type: replace
Abstract: Large language models often lose track of persistent instructions and relevant information as multi-turn conversations grow. We study this cumulative contextual decay through three related failure modes: attention pollution, dilution, and drift. We propose REA(Role-aware Heuristic Episodic Attention), a context-management framework that assigns different persistence and representation policies to instructions and episodic interactions. Instructional Memory retains identified global constraints in a dedicated prefix. Episodic Memory preserves user inputs and compresses model replies, while heuristic retrieval selects raw text, compressed representations, or omission for each historical turn. On Long-MT-Bench+, REA improves the judge score from 6.32 to 7.36 on a 10-point scale, a 16.5% relative gain over the Vanilla baseline, and reduces average latency by 2.91x. Additional evaluations show aggregate gains on three backbones spanning 1.7B-7B parameters and on Chinese and English role-playing tasks. These results support role-aware context management as a practical approach to maintaining conversational continuity and instruction adherence.
