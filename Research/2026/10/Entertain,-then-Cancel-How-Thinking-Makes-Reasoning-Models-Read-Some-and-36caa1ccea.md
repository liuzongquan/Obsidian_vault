---
title: "Entertain, then Cancel: How Thinking Makes Reasoning Models Read Some and Or Literally"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 76
published: "2026-10-17T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.21204"
tags: ["思考长度", "会话含义", "some/or"]
---

# Entertain, then Cancel: How Thinking Makes Reasoning Models Read Some and Or Literally

论文发现增加思考会让推理模型按字面理解 some 与 or 并取消其会话含义，早期解读提前作答可恢复这些推断。

[阅读原文](https://arxiv.org/abs/2610.21204)

## 内容

arXiv:2610.21204v1 Announce Type: new
Abstract: When a speaker says ``some students passed'', listeners infer that not all of them did. Reasoning models now let users decide how long a model thinks before it answers, but we do not know what extra thinking does to such everyday inferences. We study this directly: we keep a model's weights fixed, change only how much it thinks, and record which reading it chooses. A second tool cuts the model's own reasoning at successive points and asks for an answer, showing where the reading changes. Thinking makes models read logical words as logic: it cancels the implicatures of \emph{some} (\emph{not all}) and \emph{or} (\emph{not both}) in most tested open reasoning models and in GPT-5, while context-driven inferences such as indirect answers improve. The trace shows why: models first entertain the enriched reading and cancel it later. Answering from that early reading, an exploratory inference-time remedy, recovers these implicatures without losing literal accuracy. Evaluations of reasoning models should measure how they interpret, not only how accurate they are.
