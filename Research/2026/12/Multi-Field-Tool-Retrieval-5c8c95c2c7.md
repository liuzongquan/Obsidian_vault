---
title: "Multi-Field Tool Retrieval"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 78
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2602.05366"
tags: ["工具检索", "多字段建模", "文档对齐"]
---

# Multi-Field Tool Retrieval

提出多字段工具检索框架，针对工具文档不完整、语义粒度不匹配与多维度效用建模，在五个数据集上达SOTA。

[阅读原文](https://arxiv.org/abs/2602.05366)

## 内容

arXiv:2602.05366v2 Announce Type: replace-cross
Abstract: Integrating external tools enables Large Language Models (LLMs) to interact with real-world environments and solve complex tasks. Given the growing scale of available tools, effective tool retrieval is essential to mitigate constraints of LLMs' context windows and ensure computational efficiency. Existing approaches typically treat tool retrieval as a traditional ad-hoc retrieval task, matching user queries against the entire raw tool documentation. In this paper, we identify three fundamental challenges that limit the effectiveness of this paradigm: (i) the incompleteness and structural inconsistency of tool documentation; (ii) the significant semantic and granular mismatch between user queries and technical tool documents; and, most importantly, (iii) the multi-aspect nature of tool utility, that involves distinct dimensions, such as functionality, input constraints, and output formats, varying in format and importance. To address these challenges, we introduce Multi-Field Tool Retrieval, a framework designed to align user intent with tool representations through fine-grained, multi-field modeling. Experimental results show that our framework achieves SOTA performance on five datasets and a mixed benchmark, exhibiting superior generalizability and robustness.
