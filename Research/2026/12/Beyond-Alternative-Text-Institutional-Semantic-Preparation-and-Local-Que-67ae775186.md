---
title: "Beyond Alternative Text: Institutional Semantic Preparation and Local Question Answering for STEM Documents"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 74
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.39552"
tags: ["无障碍阅读", "STEM文档", "本地问答"]
---

# Beyond Alternative Text: Institutional Semantic Preparation and Local Question Answering for STEM Documents

提出机构预生成语义层、读者端小模型本地问答的架构，用于STEM文档无障碍访问。

[阅读原文](https://arxiv.org/abs/2611.39552)

## 内容

arXiv:2611.39552v1 Announce Type: new
Abstract: A scientific graphic can be consulted for its overall pattern, a particular value, or a comparison. For a blind user relying on screen-reader software, a short description may omit the needed detail, while an exhaustive one can turn a simple lookup into lengthy listening. We present a proof-of-concept preparer/reader architecture that separates the amount of information stored from the amount the reader must hear. The institution bears the cost and processing time of using a large, multimodal, reasoning-capable language model to interpret each document once. Preparer software records descriptions, structured data, numerical facts, and source references in a reusable semantic layer. This deliberately verbose layer is intended for machine consumption, not sequential narration to the user: its detail occupies storage rather than listening time. Reader software retrieves relevant evidence from this layer for a small, CPU-based language model to answer the user's questions. The reader targets ordinary consumer laptops and operates without a dedicated GPU or internet connection once the software, models, and document package are installed. Direct document reading remains available, and responsibility for accessible publication and quality assurance remains with the institution. Question answering supplements these obligations rather than replacing them. An initial evaluation of four local models reveals incorrect or incomplete answers and timeouts, showing that prepared evidence alone does not ensure reliable answers. The prototype establishes an inspectable preparation-to-reading workflow; dependable question answering and accessibility benefits remain to be demonstrated.
