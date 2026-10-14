---
title: "Engram Injection: A Study of Temporal Validity in Parametric Language-Model Memory"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 80
published: "2026-10-14T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.15882"
tags: ["Engram Injection", "时间有效性", "参数记忆"]
---

# Engram Injection: A Study of Temporal Validity in Parametric Language-Model Memory

研究参数化语言模型记忆的时间有效性，Engram Injection用LoRA和FiLM注入时钟，发现适配器无法按时间选择事实版本。

[阅读原文](https://arxiv.org/abs/2610.15882)

## 内容

arXiv:2610.15882v1 Announce Type: new
Abstract: A stored fact may stop being valid when a user changes a preference or an event replaces an earlier one. We study whether a language model can learn these changes in its parameters and answer correctly from only a question and the current time. Engram Injection stores facts in LoRA adapters and supplies the clock through FiLM conditioning on a frozen Qwen2.5-3B-Instruct model. We compare it with additive clock conditioning, prompting with the full dated history, and retrieving four dated records. We train six matched adapters across three seeds after fixing a sampler that could admit test-age examples into training. The training audit reports no such examples among 127,760 evaluated training inputs. On 62 pairs of questions asked before and after an update, at an elapsed age of seven days excluded from training, both adapter methods answer zero pairs correctly under the primary blinded assistant review with order code 1 held fixed. Full-history prompting answers 59/62 pairs correctly, and retrieval answers 62/62. Separate experiments show that adapters can store facts and that removable memory units can support local deletion. Combining fact selection with time-based version selection remains unsuccessful. These results separate learning a fact from learning when to use it.
