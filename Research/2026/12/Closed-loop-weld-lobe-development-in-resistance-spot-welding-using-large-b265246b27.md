---
title: "Closed-loop weld lobe development in resistance spot welding using large language models"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 79
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.40230"
tags: ["电阻点焊", "焊接波瓣", "LLM工艺决策"]
---

# Closed-loop weld lobe development in resistance spot welding using large language models

用LLM闭环选择焊接参数开发焊接波瓣，30次试焊后Claude的IoU达0.902。

[阅读原文](https://arxiv.org/abs/2611.40230)

## 内容

arXiv:2611.40230v1 Announce Type: new
Abstract: Weld lobe development is an important task in industrial resistance spot welding (RSW) because the lobe defines the combinations of welding current and welding time that produce acceptable welds. Welding engineers find the lobe boundaries through repeated trial welds and must repeat the trials whenever materials, equipment, or operating conditions change, which costs time, material, and labor. Large language models (LLMs) have been applied to manufacturing tasks such as knowledge retrieval, question answering, and process data analysis, but it is not known whether they can make quantitative process decisions. This paper proposes a closed-loop weld lobe development method for RSW using LLMs. In each iteration, the LLM selects the welding schedule for the next trial weld and updates its lobe prediction from the trial results collected so far. No task-specific training is required. We evaluate the method with Gemma, Claude Sonnet 5.5, and GPT-5.6 on eleven weld lobes from four open-access studies, using a virtual trial-welding laboratory built from the source data to return trial outcomes. After 30 trial welds, the mean interval intersection over union (IoU) between the predicted and reference lobes is 0.695, 0.902, and 0.821 for Gemma, Claude, and GPT, respectively. Two machine-learning baselines, Bayesian information-gain selection with Bayesian estimation and proximal policy optimization with Deep Sets, reach 0.871 and 0.769. Without trial feedback, the same LLMs recommend schedules poorly, with at most 33.3% of the recommended schedules falling inside the lobe. General-purpose LLMs can therefore develop weld lobes from trial feedback about as accurately as specialized machine-learning methods. The same approach could be used for other process development tasks in manufacturing where a process window is found through sequential experiments.
