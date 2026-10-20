---
title: "Persistent Memory and Iterative Improvement in an LLM Agent for Chinese-Character Drawing"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 74
published: "2026-10-20T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.24090"
tags: ["LLM Agent", "持久记忆", "汉字绘制"]
---

# Persistent Memory and Iterative Improvement in an LLM Agent for Chinese-Character Drawing

研究持久记忆对LLM Agent汉字绘制的影响，自由笔记使首次成功率提升4.6个百分点。

[阅读原文](https://arxiv.org/abs/2610.24090)

## 内容

arXiv:2610.24090v1 Announce Type: new
Abstract: Does persistent memory accumulated from previous attempts help an LLM agent solve new problems, and does memory design affect that benefit? We study programmatic Chinese-character drawing across five agent conditions attempting the same 668 items. Accumulated memory produces modest aggregate gains despite substantial growth in the memory stores: free-form notes improve first-attempt success by 4.6 percentage points, while a design combining free-form memory with reusable code improves it by 2.8 points. The two designs do not differ significantly overall, but the code bank shows a suggestive advantage on later, harder items. A separate post-hoc comparison finds a much larger improvement when the code-bank agent receives privileged, target-specific structural supervision. The agent can therefore exploit highly informative structural guidance, although the privileged per-item information does not establish what could have been learned from experience alone. These results suggest that memory design may affect where accumulated experience becomes useful, even when its average benefit is modest.
