---
title: "Retrieved but Not Read: Understanding Why Search-Augmented LLMs Fail to Use Available Evidence"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 79
published: "2026-10-16T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.21731"
tags: ["搜索增强LLM", "证据使用", "过时答案"]
---

# Retrieved but Not Read: Understanding Why Search-Augmented LLMs Fail to Use Available Evidence

论文发现模型常只读搜索摘要不打开页面，导致过时答案与不忠实引用，证据可用不等于被使用。

[阅读原文](https://arxiv.org/abs/2610.21731)

## 内容

arXiv:2610.21731v1 Announce Type: cross
Abstract: Web search allows LLMs to access up-to-date information, but it remains unclear why they sometimes produce outdated answers even when relevant evidence is available. To study this problem, we construct temporal facts whose values changed after the models' training cutoffs. We evaluate one proprietary model under deployed web search and six open-weight model configurations under controlled retrieval. We find that models often answer from search snippets without opening the source pages, which is associated with higher rates of outdated answers and unfaithful citations. Our controlled experiments and layer-wise analysis reveal a gap between the availability of evidence and its effective use. Even when retrieved evidence influences internal predictions, models may still favour outdated information in their final answers. We hope these findings will help advance research on the reliable use of retrieved evidence in search-augmented LLMs.
