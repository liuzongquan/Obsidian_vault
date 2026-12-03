---
title: "One Token Flips the Verdict: Hypergraph Propagation and State Readout Dissociate in Selective Belief Revision"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 78
published: "2026-12-03T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.03544"
tags: ["信念修正", "超图传播", "状态读出"]
---

# One Token Flips the Verdict: Hypergraph Propagation and State Readout Dissociate in Selective Belief Revision

在8B模型中揭示信念修正的传播-读出分离，单token由partial变full使二状态准确率从12.9%升至82.6%。

[阅读原文](https://arxiv.org/abs/2612.03544)

## 内容

arXiv:2612.03544v1 Announce Type: new
Abstract: Selective belief revision requires propagating evidence changes while preserving judgments whose justification remains unchanged. We identify a propagation-readout dissociation in two 8B language models. We introduce Evidence-Intervention-Claim (EIC) to track each claim's supporting and opposing coverage as evidence changes. Updating intermediate hypergraph sources improves multihop revision over matched StaticSource training by 9.01 points on FLDx2-formal and 34.34 on EntailmentBank across three Qwen seeds. Yet pairing a graph-recoverable partial endpoint with itself reduces Qwen's joint accuracy from 94.94% to 11.24%, despite unchanged endpoint evidence and a bitwise-identical graph residual. Changing only the preceding state token from partial to full raises conditional second-state partial accuracy from 12.92% to 82.58%. Crossed interventions separate token, companion-evidence, and generated-history effects; a pre-specified prospective source-disjoint replication supports the same pattern. Frozen probes reveal decodable correct-state information on failed endpoints, and source-trajectory interventions demonstrate causal influence on native predictions. The dissociation also persists, though attenuated, when oracle graphs are replaced at inference by cross-fitted predicted graphs in an additional Qwen control. A matched Shared/Masked comparison isolates generated-label visibility while preserving training coverage, paired output grammar, supervision, and main-decoder forward-token budget. On non-identical evidence views missing different necessary premises but warranting partial at both endpoints, Joint accuracy rises from 8.37% to 59.67% across three Qwen seeds, at original-task affected/preserved/multihop Joint costs of 2.03/0.10/3.91 points. These findings identify generated-label visibility as a controllable source of judgment errors and quantify the preservation-update trade-off.
