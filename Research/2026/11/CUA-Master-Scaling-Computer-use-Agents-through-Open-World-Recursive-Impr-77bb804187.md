---
title: "CUA-Master: Scaling Computer-use Agents through Open-World Recursive Improvements"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 84
published: "2026-11-03T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.03126"
tags: ["CUA-Master", "电脑使用智能体", "OSWorld 80.2"]
---

# CUA-Master: Scaling Computer-use Agents through Open-World Recursive Improvements

提出嵌套双环递归改进框架训练电脑使用智能体，CUA-Master-27B在OSWorld验证集得分80.2。

[阅读原文](https://arxiv.org/abs/2611.03126)

## 内容

arXiv:2611.03126v1 Announce Type: new
Abstract: Despite recent advances in CUAs, their development remains constrained by the limited diversity, controllability, and reliability of interaction data. Moreover, conventional optimization pipelines lack iterative feedback, while existing recursive improvement approaches often rely on self-generated experiences, limiting ability expansion and yielding diminishing returns. To address these challenges, we introduce CUA-Master, a nested double-loop recursive improvement framework. At the system level, an outer world-data-model flywheel continuously incorporates open-world corpus and leverages evolving model weaknesses to guide subsequent data construction and optimization iterations. At the data level, an inner flywheel couples open-world seeding and autocatalytic propagation. The former mines authentic workflows as seed tasks from instructional videos, and employs visual-semantic dual-path trajectory reconstruction; The latter transforms these seeds into reusable primitives for controllable synthesis of diverse, complex, and verifiable tasks. To enable efficient and reliable trajectory collection, we further introduce a feedback-guided snapshot-rollback retry mechanism in various real environments. Extensive experiments demonstrate that CUA-Master-27B achieves competitive performance across GUI-only and GUI-CLI hybrid benchmarks, scoring 80.2 on OSWorld Verified, 36.9 on OSWorld 2.0, 43.9 on WeaveBench, and 25.0 on Agents' Last Exam. Our framework also substantially improves the quality and efficiency of data synthesis, and exhibits continuous gains across recursive iterations.
