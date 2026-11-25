---
title: "Graph Construction and Matching for Imperative Programs using Neural and Structural Methods"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 70
published: "2026-11-25T13:00:00+08:00"
link: "https://arxiv.org/abs/2604.26578"
tags: ["程序图构建", "CodeBERT", "验证复用"]
---

# Graph Construction and Matching for Imperative Programs using Neural and Structural Methods

将带注释的命令式程序转为类型化属性图，结合AST解析与语义嵌入以支持验证产物复用。

[阅读原文](https://arxiv.org/abs/2604.26578)

## 内容

arXiv:2604.26578v4 Announce Type: replace-cross
Abstract: Reusing verification artefacts requires identifying structural and semantic similarities across programs and their specifications. In this paper, we focus on graph construction as a foundational step toward this goal. We present a pipeline that converts imperative programs and their annotations into typed, attributed graphs. Our experiments cover datasets including C with ACSL, Java with JML, and Dafny programs. The pipeline integrates abstract syntax tree parsing with semantic embeddings derived from models such as SentenceTransformer and CodeBERT. This enables the generation of graph representations that capture both structural relationships and semantic context. Our results show that consistent graph representations can be constructed across different languages and annotation styles. This work provides a practical basis for future steps in semantic enrichment and approximate graph matching for scalable verification artefact reuse.
