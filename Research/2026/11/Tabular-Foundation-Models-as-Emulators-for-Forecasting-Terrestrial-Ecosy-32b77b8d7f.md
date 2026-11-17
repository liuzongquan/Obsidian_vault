---
title: "Tabular Foundation Models as Emulators for Forecasting Terrestrial Ecosystem Dynamics"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 77
published: "2026-11-17T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.20468"
tags: ["TabPFN-3.5", "生态模拟", "ED模型"]
---

# Tabular Foundation Models as Emulators for Forecasting Terrestrial Ecosystem Dynamics

比较TabPFN-3.5与两种DeepED在CarbonGlobe上的表现，SSP5-8.5下其在高度、AGB、土壤碳与LAI上最准。

[阅读原文](https://arxiv.org/abs/2611.20468)

## 内容

arXiv:2611.20468v1 Announce Type: cross
Abstract: Process-based terrestrial biosphere models such as the Ecosystem Demography (ED) model underpin global carbon budgets, but their cost limits global, high-resolution and scenario-rich simulation. Deep emulators such as DeepED reduce that cost but require task-specific architectures and training. Tabular foundation models offer a different route: TabPFN predicts new rows by in-context learning, without being trained on the task. We compare TabPFN-3.5 with two DeepED baselines, $DeepED\_{LSTM}$ and $DeepED\_{Transformer}$, on CarbonGlobe's overall evaluation, which trains on a uniform 1/16 sample of sites and tests on the other 50,779, predicting the 40-year state of all seven ED outputs. We then test every model, trained on present-day data only, on ED runs forced by SSP1-2.6 and SSP5-8.5 for 2021--2060 in six continental forest regions. With no training, TabPFN-3.5 has the lowest present-day height error of the three models and is within 4% of $DeepED\_{LSTM}$ for soil carbon, but is less accurate for AGB, LAI and the carbon fluxes. In 2060, errors are several times larger than at the same sites under present-day forcing, and every model underestimates the biomass that ED gains. Under SSP5-8.5, TabPFN-3.5 is the most accurate model for height, AGB, soil carbon and LAI, with the lowest AGB error in all six regions, although, unlike ED, it predicts no larger biomass gain than under SSP1-2.6. Under SSP1-2.6, no model is best overall.
