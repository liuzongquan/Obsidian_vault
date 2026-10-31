---
title: "OPERA: OPamp Design by an Expert-Taught Reasoning Agent, from Specifications to Layout"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 82
published: "2026-10-30T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.39395"
tags: ["OPERA", "运放设计", "LLM智能体"]
---

# OPERA: OPamp Design by an Expert-Taught Reasoning Agent, from Specifications to Layout

提出OPERA让通用LLM智能体从规格到版图设计CMOS运放，六款版图DRC/LVS通过并满足15个PVT角。

[阅读原文](https://arxiv.org/abs/2610.39395)

## 内容

arXiv:2610.39395v1 Announce Type: cross
Abstract: Analog flows from specifications to a signed-off layout rarely run without manual iteration. Recent large language model (LLM) agents size circuits with optimizer loops over the device dimensions and stop at the schematic. We present OPERA (OPamp design by an Expert-taught Reasoning Agent), in which a general-purpose LLM agent designs CMOS opamps from specifications to post-layout sign-off with open-source tools. First, the designer teaches the agent the gm/ID method: map the specifications to transconductances and minimum currents, choose gm/ID per device role from characterized lookup tables, and size from equations, leaving a few knobs to search and an explainable design. Second, the agent learns the gLayout framework and taught layout practice, and writes a reusable layout generator that closes the layout and extraction loop at designer-approved gates. In SKY130, the agent designed a shared constant-gm bias and six opamps (5T, folded-cascode and telescopic OTAs; Miller, folded-cascode and telescopic two-stage) for fun >= 50 MHz, PM >= 60 degrees, SR 25 V/{\mu}s into 1 pF and a minimum dc gain of 30 to 60 dB. All six layouts are DRC-clean and LVS-matched, and their extracted netlists meet every target at all 15 PVT corners ( fun >= 53.7 MHz, PM >= 62.1 degrees, SR >= 27.9 V/{\mu}s). The benchmark netlists are released at https://github.com/AMPICLab/AMPICBench.
