---
title: "Analytical Design of a Secure Edge--Cloud Watchlist Identification Pipeline for Road Surveillance"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 70
published: "2026-12-02T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.00106"
tags: ["边缘云", "人脸识别", "监控管线"]
---

# Analytical Design of a Secure Edge--Cloud Watchlist Identification Pipeline for Road Surveillance

设计路侧监控边缘-云名单识别管线，边缘仅转发1.205%候选，上行带宽与云端推理大幅下降，并量化告警精确率随基率衰减。

[阅读原文](https://arxiv.org/abs/2612.00106)

## 内容

arXiv:2612.00106v1 Announce Type: cross
Abstract: Motivation. Roadside cameras searching for people on a court-authorized watchlist see millions of uninvolved drivers a day, so uplink, cloud load, and wrongful stops must be held down together. Objective. We design a fail-closed edge-cloud pipeline for open-set face identification and derive how one edge threshold sets its error, capacity, latency, and alert precision. Methodology. An edge IR-18 gate forwards only quality-qualified candidates, each encrypted, signed, and committed to a permissioned ledger, to an IR-50 cloud stage that verifies them before decryption. Chain-rule identities condition cloud rates on edge acceptance, so cascade error is propagated without assuming independent stages. Findings. Across 1,000 cameras the edge forwards 1.205% of probes, cutting uplink from 245.76 to 2.96 Mbit/s and cloud inference by 98.80%, for a 2.5-point loss in true-positive identification rate (85.5% versus 88.0%) at an equal false-positive identification rate of 9.6 x 10^-6. Impact. Positive predictive value falls from 89.9% to 8.2% as prevalence drops from 10^-4 to 10^-6, so an alert is a lead for a human analyst, never an enforcement trigger. Novelty. One model ties open-set error, capacity, provenance, and base rates to a single threshold. Its recognition rates are specified operating points, and we give the protocol to measure them.
