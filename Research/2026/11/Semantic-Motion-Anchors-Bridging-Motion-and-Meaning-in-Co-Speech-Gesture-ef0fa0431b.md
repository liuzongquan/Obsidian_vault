---
title: "Semantic Motion Anchors: Bridging Motion and Meaning in Co-Speech Gestures"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 76
published: "2026-11-11T13:00:00+08:00"
link: "https://arxiv.org/abs/2605.30608"
tags: ["语义动作锚点", "共同语音手势", "BEAT2"]
---

# Semantic Motion Anchors: Bridging Motion and Meaning in Co-Speech Gestures

提出语义动作锚点，将3D手势离散化并语言化为结构化描述做对比监督，BEAT2文本到手势R@1提升8.2%。

[阅读原文](https://arxiv.org/abs/2605.30608)

## 内容

arXiv:2605.30608v4 Announce Type: replace
Abstract: Learning a shared representation between spoken text and gesture is central to co-speech gesture retrieval, synthesis, and understanding, but remains challenging for semantically meaningful gestures whose communicative intent is not captured by motion alone. Direct contrastive alignment between transcripts and continuous motion embeddings often overemphasizes low-level kinematics and misses the symbolic content of semantic gestures. We propose semantic motion anchors, natural-language abstractions of gesture motion capturing physical form and communicative intent. Our method discretizes 3D gestures into body-hand motion primitives, verbalizes them into structured descriptions, and grounds them in the transcript to provide auxiliary contrastive supervision. On BEAT2, our method improves text-to-gesture R@1 by 8.2% over a direct text-motion baseline and outperforms prior retrieval approaches on text to gesture and gesture to text retrieval directions. Beyond aggregate retrieval metrics, semantic motion anchor supervision helps retrieve gestures that are semantically meaningful for the spoken query, rather than defaulting to generic motion patterns. A downstream retrieval-augmented gesture generation study showed that users significantly preferred gestures retrieved by our approach over a retrieval-augmented generation baseline, demonstrating that semantically grounded retrieval translates to gestures that better convey communicative intent in downstream generation.
