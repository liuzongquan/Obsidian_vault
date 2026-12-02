---
title: "Beyond Accuracy: Evaluating Evidence Preservation under Visual Token Pruning in MLLMs"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 78
published: "2026-12-02T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.01178"
tags: ["视觉token剪枝", "证据保留", "MLLM"]
---

# Beyond Accuracy: Evaluating Evidence Preservation under Visual Token Pruning in MLLMs

从证据保留角度评估MLLM视觉token剪枝，发现恢复证据token比恢复等量非证据token带来更大性能恢复，相同准确率可掩盖不同证据保留。

[阅读原文](https://arxiv.org/abs/2612.01178)

## 内容

arXiv:2612.01178v1 Announce Type: new
Abstract: Multimodal large language models (MLLMs) achieve strong performance across vision--language tasks, but processing hundreds of visual tokens incurs substantial inference cost. Visual token pruning reduces this overhead, yet current evaluations mainly focus on aggregate accuracy and efficiency. This leaves an important question unanswered: does pruning preserve question-relevant visual evidence associated with correct prediction? We study this from an evidence-centric perspective by aligning retained tokens with scene-graph, OCR, and object annotations. Using token-count-matched restoration of dropped evidence and non-evidence tokens, we test whether evidence loss contributes to pruning-induced errors. Across multiple pruning methods, token budgets, and MLLMs, restoring evidence yields substantially greater recovery than restoring the same number of non-evidence tokens, while similar task accuracy can conceal markedly different evidence-preservation behavior. Our findings highlight evidence preservation as an important complementary criterion for evaluating visual token pruning.
