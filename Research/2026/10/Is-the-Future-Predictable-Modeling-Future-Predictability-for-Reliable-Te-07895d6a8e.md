---
title: "Is the Future Predictable? Modeling Future Predictability for Reliable Temporal Reasoning"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 79
published: "2026-10-14T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.14073"
tags: ["时间推理", "未来可预测性", "置信度"]
---

# Is the Future Predictable? Modeling Future Predictability for Reliable Temporal Reasoning

提出ChronoRegime任务与CTR框架，按未来可预测性调节作答承诺，较普通问答基线严格准确率提升6.7点、幻觉率降低18.4点。

[阅读原文](https://arxiv.org/abs/2610.14073)

## 内容

arXiv:2610.14073v1 Announce Type: cross
Abstract: Large language models (LLMs) remain unreliable when reasoning about the future. Existing models often overlook the difference among future states, committing to specific answers even when the queried facts are inherently volatile. To capture this challenge, we introduce ChronoRegime, a future-oriented temporal reasoning task that requires models to determine whether historical temporal evidence justifies commitment to a future answer. Furthermore, we propose Confidence-Aware Temporal Reasoning (CTR), a framework that estimates future predictability from temporal dynamics and regulates answer commitment accordingly. Rather than performing unconditional forecasting, CTR commits only when the reconstructed evidence supports the target future state. Across multiple LLMs, CTR improves strict overall accuracy by 6.7 percentage points and reduces hallucination rates by 18.4 percentage points on average over the plain QA baseline. These results demonstrate that explicit predictability assessment is an effective mechanism for safer and more reliable temporal reasoning under future uncertainty.
