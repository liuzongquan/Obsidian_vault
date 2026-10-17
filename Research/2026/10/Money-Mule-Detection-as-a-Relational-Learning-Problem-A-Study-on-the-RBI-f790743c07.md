---
title: "Money-Mule Detection as a Relational Learning Problem: A Study on the RBIH NFPC Dataset"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 70
published: "2026-10-17T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.21314"
tags: ["洗钱检测", "异构图", "RBIH数据集"]
---

# Money-Mule Detection as a Relational Learning Problem: A Study on the RBIH NFPC Dataset

论文将账户级洗钱识别建模为异构图学习，在 4 亿笔交易的 RBIH 数据上以 83% 精确率召回九成骡子账户。

[阅读原文](https://arxiv.org/abs/2610.21314)

## 内容

arXiv:2610.21314v1 Announce Type: new
Abstract: Money-mule networks move criminal funds through many small transfers, each of which looks ordinary on its own. What marks an account as a mule lies outside any single transfer: in the counterparties and addresses its network shares, and in the shape of its activity over time. Production systems remain largely rule-based and see neither, while most research classifies transactions rather than accounts, recovering account-level risk only by aggregating afterwards. We instead score the account directly, reading the bank's relational schema as a heterogeneous graph in which rows are nodes and foreign keys are edges. Each account is scored from a multi-hop neighbourhood using per-column encoders, a relative-time encoding and HeteroGraphSAGE message passing, with that neighbourhood restricted to rows predating the account's own pre-flag cutoff so that no model sees evidence recorded only after the account was flagged. On a five-year Reserve Bank Innovation Hub (RBIH) retail-banking dataset of 400 million transactions and 94{,}063 labelled accounts, 2.6\% of them confirmed mules, we compare against RelGNN, XGBoost, LightGBM and CatBoost trained on identical labels, splits and cutoffs. Our detector recovers nine in ten held-out mules at 83\% precision and a 0.5\% false-alarm rate, finding 115 more mules than the strongest tree ensemble given the same evidence. At the tuned thresholds the gap is mostly in recall: XGBoost and LightGBM lead across the first hundred alerts, but only the graph models hold their precision deep into the queue. Since the graph is the schema itself and every score is dated per account, the approach deploys on a bank's existing database without a custom feature graph build.
