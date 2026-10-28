---
title: "Mechanistic Failure Modes of Weight Pruning in Transformer Language Models"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 80
published: "2026-10-28T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.37126"
tags: ["权重剪枝", "IOI电路", "机制分析"]
---

# Mechanistic Failure Modes of Weight Pruning in Transformer Language Models

以IOI电路为真值做因子化剪枝实验，发现幅度神经元剪枝30%时反转Name Mover贡献，困惑度却显示损伤更小。

[阅读原文](https://arxiv.org/abs/2610.37126)

## 内容

arXiv:2610.37126v1 Announce Type: cross
Abstract: Pruned language models are judged almost entirely by accuracy and perplexity, which assumes that preserved output behaviour implies preserved internal computation. We test this assumption with a factorial pruning study on GPT-2, crossing two importance criteria (magnitude, random), two component types (attention heads, MLP neurons) and three sparsity levels (3%, 50%, 70%). Using the fully characterised indirect object identification (IOI) circuit as ground truth, we measure circuit integrity with activation patching, path patching and direct logit attribution. We find two qualitatively distinct failure modes. Magnitude head pruning >= zeroes the circuit: output-facing heads are removed, and the model falls to near-chance. Magnitude neuron pruning at 30% inverts it: all 26 circuit heads remain intact, but Name Mover contributions flip sign, and the model systematically prefers the wrong name (17.7% accuracy). Perplexity ranks it as less damaged than random head pruning (74.6 vs 140.1). A replication of the Greater-Than circuit shows that the critical component type depends on the circuit's architecture. These results show that output metrics and structural checks can both miss mechanistic damage, motivating circuit-level causal analysis as a complementary evaluation of compressed language models.
