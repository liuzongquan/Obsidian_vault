---
title: "Large language models underrepresent malice and overreport virtue"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 82
published: "2026-11-03T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.01332"
tags: ["动机归因", "线性探针", "LLM偏差"]
---

# Large language models underrepresent malice and overreport virtue

通过线性探针比较LLM内部状态与评分，发现模型对恶意动机信号较弱、对善意动机在报告阶段放大。

[阅读原文](https://arxiv.org/abs/2611.01332)

## 内容

arXiv:2611.01332v1 Announce Type: new
Abstract: People increasingly use large language models (LLMs) to interpret others' behaviour, often assuming that LLMs infer motives as humans do. Aligned LLMs attribute more benevolent and less malevolent motives to a whistleblower than humans do, but ratings alone cannot reveal whether these differences arise in internal representations or at report. Here we compare linear-probe readouts of LLMs' internal states with their own ratings at the same prompt position for four motives, in two preregistered studies. For the two malevolent motives, self-interest and intent to harm, internal and expressed readouts did not differ: the lower ratings reflect weaker signal along the probed directions, not suppression at output. For the two benevolent motives, duty and concern for others, expressed ratings exceeded the internal readouts, indicating amplification at report. In free text the model rarely volunteered a motive against the colleague, far less often than humans did, yet produced one readily once the scenario supplied a reason. Shifting the internal representation along a malevolent-motive direction brought both malevolent ratings to the human level, whereas the rating of duty yielded only past a threshold at which the other motives had overshot. LLMs' more charitable motive profile thus has two distinct sources: reduced malevolent signal in the probed representation and amplified benevolent attribution at report.
