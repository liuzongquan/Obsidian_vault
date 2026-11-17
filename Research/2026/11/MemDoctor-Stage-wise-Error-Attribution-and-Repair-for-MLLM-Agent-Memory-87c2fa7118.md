---
title: "MemDoctor: Stage-wise Error Attribution and Repair for MLLM Agent Memory"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 82
published: "2026-11-17T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.21019"
tags: ["MemDoctor", "多模态记忆", "错误归因"]
---

# MemDoctor: Stage-wise Error Attribution and Repair for MLLM Agent Memory

论文提出MemDoctor按Write/Update/Retrieve/Answer四阶段归因修复，4B骨干在Mem-Gallery和MemLens超8B基线。

[阅读原文](https://arxiv.org/abs/2611.21019)

## 内容

arXiv:2611.21019v1 Announce Type: new
Abstract: Multimodal large language models (MLLMs) now assist users across sessions of images and text, carried by an external memory of what was said and shown. When such an assistant answers wrongly, the failure usually began earlier, in how a record was written, updated or retrieved, and the answer alone does not say where. We formalize multimodal memory as four stages, Write, Update, Retrieve and Answer, and define nine error types across them. A stage-resolved analysis on Mem-Gallery traces most failures to a source stage, and most of those lie before the answer. Injecting known errors against fact-preserving control edits, we then follow each tainted record downstream. Early errors survive to the answer as apparent evidence, and hurt most when no other record holds the fact. A diagnosis that trusts the quoted evidence therefore blames the stage where the error surfaces, not the one where it began. We propose MemDoctor, in which the MLLM that built the memory diagnoses its own failures. It traces each needed fact backward through the four stages, accepts a diagnosis only when the cited evidence is found in memory, and repairs that stage before answering again. On a 4B backbone, MemDoctor improves accuracy on both Mem-Gallery and MemLens, outperforming all evaluated 8B baselines, and the same loop also improves MuRAG and A-Mem.
