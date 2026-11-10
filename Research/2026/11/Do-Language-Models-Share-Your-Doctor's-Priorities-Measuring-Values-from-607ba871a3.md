---
title: "Do Language Models Share Your Doctor's Priorities? Measuring Values from Clinical Decisions"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 78
published: "2026-11-10T13:00:00+08:00"
link: "https://arxiv.org/abs/2605.18738"
tags: ["ValuePrism", "临床价值", "医疗决策"]
---

# Do Language Models Share Your Doctor's Priorities? Measuring Values from Clinical Decisions

提出ValuePrism，用50个经医师复核的临床困境测量模型价值优先级，发现模型决策高度一致且多数落在医师参考区间内。

[阅读原文](https://arxiv.org/abs/2605.18738)

## 内容

arXiv:2605.18738v2 Announce Type: replace
Abstract: Clinical decisions often require weighing autonomy, beneficence, nonmaleficence, and justice. Reasonable physicians may prioritize these values differently, yet the values that language models bring to medical advice remain poorly characterized. We introduce ValuePrism, an instrument for measuring value priorities from clinical decisions. ValuePrism combines a benchmark of 50 clinical dilemmas, each reviewed by two physicians, with an attribution method that estimates relative value priorities from choices between medically reasonable recommendations. Each case presents a clinical vignette and two mutually exclusive recommendations designed so that choosing one necessarily promotes certain values at the expense of others. Applying the instrument to frontier language models and a US-based physician panel, we find that models frequently acknowledge values favoring both recommendations but make highly consistent decisions across repeated queries, even on cases that sharply divide physicians. The ValuePrism attribution method shows that both physicians and language models express differentiated value priorities. Collectively, model values exhibit substantial diversity and most tend to fall within the physician-panel reference range. Nevertheless, a single model deployed unchecked would amplify its particular values to patients at scale. ValuePrism provides a common basis for measuring and comparing the clinical value priorities expressed by language models and physicians. Data and code are available at https://github.com/payalchandak/value-prism.
