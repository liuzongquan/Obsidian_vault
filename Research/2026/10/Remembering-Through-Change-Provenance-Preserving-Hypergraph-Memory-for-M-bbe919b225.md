---
title: "Remembering Through Change: Provenance-Preserving Hypergraph Memory for Multimodal Agents"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 82
published: "2026-10-22T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.29995"
tags: ["MHG-Mem", "多模态记忆", "超图"]
---

# Remembering Through Change: Provenance-Preserving Hypergraph Memory for Multimodal Agents

提出MHG-Mem多模态超图记忆，联合组织实体身份、状态演化和视觉证据溯源，提升跨会话任务。

[阅读原文](https://arxiv.org/abs/2610.29995)

## 内容

arXiv:2610.29995v1 Announce Type: new
Abstract: Long-term memory for multimodal agents remains challenging, as it must preserve fine-grained visual evidence while tracking entity evolution across sessions. Existing abstraction-based memories compress images into text, often discarding visually discriminative details, whereas pixel-preserving memories retain raw observations but struggle to reliably associate diverse observations with persistent entity identities and track their evolving states. To address these limitations, we propose MHG-Mem, a multimodal hypergraph memory that jointly organizes entity identity, state evolution, and provenance to visual evidence. Specifically, MHG-Mem represents distinct entity mentions and their observed facts as individual nodes, grouping identity-consistent mentions and facts through occurrence hyperedges. It then synthesizes aspect-specific evolution states from these grouped observations and links them to supporting entities, facts, and source evidence through evolutionary and evidential hyperedges. To navigate this structured memory, we introduce hypergraph-based agentic search, which adaptively selects an entry layer, traverses typed hyperedges across memory levels, and inspects source observations when fine-grained verification is required. These designs support both detailed visual verification and reasoning over cross-session state changes. Extensive experiments across three benchmarks demonstrate the effectiveness of MHG-Mem, improving performance by 8.20-9.98% over the strongest baseline.
