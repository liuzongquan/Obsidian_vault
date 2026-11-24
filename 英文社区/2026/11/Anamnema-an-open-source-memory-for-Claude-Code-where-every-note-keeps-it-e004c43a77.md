---
title: "Anamnema: an open-source memory for Claude Code where every note keeps its source lines"
source: "Hugging Face Forums"
category: "英文社区"
score: 80
published: "2026-11-25T03:30:04+08:00"
link: "https://discuss.huggingface.co/t/anamnema-an-open-source-memory-for-claude-code-where-every-note-keeps-its-source-lines/192495"
tags: ["Anamnema", "Claude Code", "记忆层"]
---

# Anamnema: an open-source memory for Claude Code where every note keeps its source lines

开源项目Anamnema为Claude Code提供自托管记忆层，用本地小模型生成带原文行号索引的笔记，附论文与小规模评测。

[阅读原文](https://discuss.huggingface.co/t/anamnema-an-open-source-memory-for-claude-code-where-every-note-keeps-its-source-lines/192495)

## 内容

Anamnema is a self-hosted memory layer for Claude Code, under Apache-2.0. An assistant that works with the same person for months starts again at every context reset; Anamnema keeps the history outside the model.

**Notes with their source.** A small local model (Gemma 4 12B, QAT Q4\_0, one 8 GB card is enough) reads the conversation and writes short notes, each with a pointer to the exact lines it came from.

**Storage and search.** Notes live in a graph with vector search (Neo4j); e5-small-v2 encodes and an ms-marco MiniLM-L6 reranker orders, both on the CPU.

**Delivery.** What fits comes back through Claude Code’s hooks: before a request, before an action, when a name is mentioned.

**Correction.** A doubtful note is checked against its source lines and corrected, and the archived record stays as it was.

**A measurement**, taken on the system Anamnema was copied from: 15 new questions, each asked in two fresh sessions with the memory on and two with it off. The off sessions could still read the project’s documents and code. Where a file held the answer, they mostly found it. For the 4 questions whose answer had only ever been said in conversation, all 8 answers were right or partly right with the memory, and at most one was partly right without it. Small numbers, one user, and two LLM judges, one of them the same model as the system.

Code: [GitHub - mattexb/Anamnema: Source-backed, self-correcting memory for long-lived AI assistants. Paper: https://doi.org/10.5281/zenodo.24438533 · GitHub](https://github.com/mattexb/Anamnema)

Paper: [Memory for the One Who Remembers: A self-correcting memory layer for a long-lived AI assistant | Zenodo](https://doi.org/10.5281/zenodo.24438533)

It installs on one Debian 13 machine. I would value criticism of the evaluation, and reports from anyone who tries it.

This post was written with AI tools, like much of the project; Aura and Elian, the AI assistants who built it with me, are named in the paper.

1 post - 1 participant

[Read full topic](https://discuss.huggingface.co/t/anamnema-an-open-source-memory-for-claude-code-where-every-note-keeps-its-source-lines/192495)
