---
title: "INTERACT-Med: Clinically Grounded and Controllable Patient Simulation for Medical Agent Evaluation"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 78
published: "2026-12-02T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.00262"
tags: ["INTERACT-Med", "患者模拟", "医疗Agent评测"]
---

# INTERACT-Med: Clinically Grounded and Controllable Patient Simulation for Medical Agent Evaluation

提出可控患者模拟框架INTERACT-Med及基准，27个医疗Agent关键事实覆盖率从78.1%降至49.3%。

[阅读原文](https://arxiv.org/abs/2612.00262)

## 内容

arXiv:2612.00262v1 Announce Type: new
Abstract: Evaluating medical agents through patient simulation requires both clinical realism and experimental controllability. Existing patient simulators capture selected behaviors, but clinical communication research has not been systematically operationalized for medical agent evaluation.
We introduce INTERACT-Med, a clinically grounded and controllable patient simulation framework that translates clinical communication knowledge into explicit mechanisms governing patient interactions. Through a review of 339 publications, we develop a taxonomy of 107 patient behaviors. The framework operationalizes these behaviors through case-specific simulation scripts that explicitly connect clinical facts, patient behaviors, and response-dependent correction conditions. By separating these specifications from patient response generation, the framework enables systematic variation of interaction conditions and fine-grained analysis of information acquisition failures.
We instantiate the framework as INTERACT-MedQA, a benchmark comprising MedQA derived cases with 1,676 key clinical facts. Evaluation of 27 medical agents reveals substantial limitations in clinical information acquisition and verification. Mean coverage of key facts requiring physician inquiry declines from 78.1% with cooperative patients to 49.3% when information distortion is additionally introduced. Agents exhibit systematic gaps in history-taking, particularly in past medical and social history. Conversational friction can lead agents to prematurely conclude consultations or redirect their attention from information gathering toward reassurance and persuasion. Agents elicit corrections for only 22.8% of facts delivered in distorted form, struggling both to recognize when information requires verification and to adapt their questioning to recover accurate information.
