---
title: "NoRA: Evaluating Grounded Reasonableness in Visual First-person Normative Action Reasoning"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 78
published: "2026-10-14T12:00:00+08:00"
link: "https://arxiv.org/abs/2606.04806"
tags: ["NoRA", "规范推理", "多模态基准"]
---

# NoRA: Evaluating Grounded Reasonableness in Visual First-person Normative Action Reasoning

发布NoRA基准，含1420段第一人称视频，要求模型自行生成并论证合理的下一步规范行动。

[阅读原文](https://arxiv.org/abs/2606.04806)

## 内容

arXiv:2606.04806v2 Announce Type: replace-cross
Abstract: LLMs and agentic systems are increasingly deployed in social environments, making normative competence critical for safe and appropriate behavior. However, existing approaches either assess normative judgment in text alone or reduce it to choosing among a fixed set of candidate actions. We argue both are insufficient. In practice, agents are never handed a menu of options; they must identify a reasonable action from scratch, grounded in visible facts and supported by inspectable reasons. We introduce NoRA, a visual first-person video benchmark that requires models to generate candidate next actions and justify each through an explicit fact-reason-action support graph. The benchmark comprises 1,420 annotated video clips, including HumanGold-190 and LLMSilver-1230 splits. Each instance is evaluated through action alignment, factual grounding, and support binding, aggregated into a single grounded reasonableness score. We benchmark 12 multimodal systems under direct, deliberate, and structured prompting regimes, finding that current VLMs frequently recover plausible actions and relevant scene facts, but consistently struggle to construct the full reasonable action space and bind selected actions to the correct local support. NoRA makes this gap measurable, shifting the evaluation question from whether a model can pick an action to whether it can justify an appropriate action for the right visible reasons. Code and dataset are available at: https://github.com/mint-philosophy/NoRA-benchmark
