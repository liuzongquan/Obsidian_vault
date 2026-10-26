---
title: "TACS-RF: Tool-driven Agentic Circuit Synthesis of RF and mmWave Modules"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 84
published: "2026-10-26T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.31882"
tags: ["TACS-RF", "EDA工具", "射频芯片"]
---

# TACS-RF: Tool-driven Agentic Circuit Synthesis of RF and mmWave Modules

TACS-RF让LLM编码智能体驱动EDA工具，半自主设计240-251GHz sub-THz发射机。

[阅读原文](https://arxiv.org/abs/2610.31882)

## 内容

arXiv:2610.31882v1 Announce Type: new
Abstract: We present the framework of TACS-RF - a Tool-driven Agentic Circuit Synthesis of RF and mmWave modules. In this framework, a large-language-model (LLM) coding agent (Claude Opus 4.8) directly drives industry-standard electronic-design-automation (EDA) tools such as Cadence Virtuoso/Spectre, Calibre, Cadence EMX, and Ansys HFSS to design RF and mmWave modules. We validate the framework through the agentic design of a 240-251 GHz sub-THz transmitter in a 90 nm SiGe BiCMOS process. The agent semi-autonomously designed the sub-blocks including a 60 GHz push-push Colpitts VCO with second-harmonic extraction, multistage differential cascode power drivers, a push-push frequency doubler, a differential bowtie antenna, and all the interstage matching networks. The transmitter chain with parasitic-extracted devices and EM-verified passives delivers +5.1 to +6.3 dBm across an 11 GHz varactor-only tuning range, phase noise of -80 to -88 dBc/Hz at 1 MHz offset while consuming a DC power of 361 mW. We describe the agent-driven design flow and the resulting division of labor between human and agent, taking a step toward a "text-to-ASIC" future for designing RF/mmWave hardware.
