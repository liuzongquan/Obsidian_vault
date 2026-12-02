---
title: "A Multi-Agent Artificial Intelligence Platform for Integrating State-of-the-Art AI Forecasting Models in the Atmospheric Sciences"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 76
published: "2026-12-02T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.00613"
tags: ["NimbusAI", "多智能体", "天气预报"]
---

# A Multi-Agent Artificial Intelligence Platform for Integrating State-of-the-Art AI Forecasting Models in the Atmospheric Sciences

提出NimbusAI多智能体系统，结合语言模型与AI气象预报模型，用自然语言向非专家交付预报。

[阅读原文](https://arxiv.org/abs/2612.00613)

## 内容

arXiv:2612.00613v1 Announce Type: new
Abstract: Data-driven emulators of NWP, such as Pangu-Weather, FuXi, the ECMWF AIFS and Google WeatherNext2, now rival operational physics-based systems at a fraction of the inference cost, and Aurora extends the approach to particulate air pollution. Their outputs, however, are global gridded fields that need dedicated compute infrastructure, analysis-grade input data and domain expertise to use, so they rarely reach the people whose decisions depend on weather and air quality. Existing language-model systems in the atmospheric sciences either assist scientists working with archived data or answer from documents, observations or a single conventional forecast service. This paper presents NimbusAI, to the authors' knowledge the first multi-agent AI system for the atmospheric sciences that couples open-weight language models, from SLMs to LLMs, with several open-weight AI weather and air quality forecasting models running on infrastructure the operator controls, and delivers their forecasts to non-expert users through natural language. A declarative registry makes six forecast sources interchangeable at runtime: conventional NWP, two hosted AI emulators, and Pangu-Weather, FuXi and Aurora run on-premise as scheduled batch jobs. Each source declares, field by field, whether a value is predicted, derived, borrowed from another model with attribution, or absent, and a missing value is reported as missing instead of being filled in. All 14 control answers on the default configuration were grounded in the retrieved data, against 12 of 14 when the same pipeline ran on laptop-class SLMs, and specialist selection reached an F1 score of 0.987 with perfect recall. Six post-hoc verification mechanisms changed the result by a single answer, so they disclose defects but do not prevent them. The changes that improved grounding were made in how sources and their capabilities are described to the agents.
