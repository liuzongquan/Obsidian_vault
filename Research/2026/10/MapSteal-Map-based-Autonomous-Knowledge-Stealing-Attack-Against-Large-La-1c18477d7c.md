---
title: "MapSteal: Map-based Autonomous Knowledge Stealing Attack Against Large Language Models"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 79
published: "2026-10-21T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.25626"
tags: ["MapSteal", "知识窃取", "黑盒LLM"]
---

# MapSteal: Map-based Autonomous Knowledge Stealing Attack Against Large Language Models

提出MapSteal结构化递归知识窃取框架，无需学生反馈，在2B-9B Qwen学生模型六个基准上具竞争力。

[阅读原文](https://arxiv.org/abs/2610.25626)

## 内容

arXiv:2610.25626v1 Announce Type: new
Abstract: Knowledge acquisition from black-box large language models (LLMs) offers a practical approach to adapting smaller student models. However, many existing methods rely on predefined queries or student feedback to guide acquisition, leaving autonomous expansion of knowledge targets an important challenge. We propose \textbf{MapSteal}, a student-independent framework for structured recursive knowledge acquisition. Starting from a small set of initial roots, MapSteal represents acquisition targets using structured states and recursively expands them through teacher-proposed directions. Question realization, proposal admission, and deduplication constrain the acquisition process, while root-aware scheduling organizes exploration under a fixed QA budget. The resulting question--answer pairs are used to adapt student models without requiring student feedback during acquisition. Experiments with Qwen3.5 students at 2B, 4B, and 9B scales show competitive downstream performance across six medical and cybersecurity benchmarks. On the 4B medical evaluation, Full MapSteal improves average accuracy by 1.17 percentage points over a simplified recursive acquisition variant. Cross-domain evaluations show that gains depend on the domain and evaluation panel. These results demonstrate the feasibility of structured, student-independent recursive acquisition while highlighting the distinction between generating acquisition targets and obtaining useful training supervision. Our code is available at \href{https://github.com/LabRAI/Mapsteal} {https://github.com/LabRAI/Mapsteal}.
