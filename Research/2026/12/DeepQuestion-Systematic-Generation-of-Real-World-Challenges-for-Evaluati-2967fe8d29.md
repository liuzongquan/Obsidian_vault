---
title: "DeepQuestion: Systematic Generation of Real-World Challenges for Evaluating LLMs Performance"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 73
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2505.24532"
tags: ["DeepQuestion", "Bloom分类", "认知层级"]
---

# DeepQuestion: Systematic Generation of Real-World Challenges for Evaluating LLMs Performance

提出DeepQuestion，按Bloom认知层级自动改写数据集提升认知复杂度，十个主流模型准确率最高下降70%。

[阅读原文](https://arxiv.org/abs/2505.24532)

## 内容

arXiv:2505.24532v3 Announce Type: replace
Abstract: While Large Language Models (LLMs) achieve near-human performance on standard benchmarks, their capabilities often fail to generalize to complex, real-world problems. To bridge this gap, we introduce DeepQuestion, a scalable, automated framework that systematically elevates the cognitive complexity of existing datasets through controlled task transformations grounded in explicit cognitive hierarchies. Based on Bloom's taxonomy, DeepQuestion generates (1) scenario-based problems to test the application of knowledge in noisy, realistic contexts, and (2) instruction-based prompts that require models to create new questions from a given solution path, assessing synthesis and evaluation skills. Our extensive evaluation across ten leading open-source and proprietary models, covering both general-purpose and reasoning LLMs, reveals a stark performance decline, with accuracy dropping by up to 70%, as tasks ascend the cognitive hierarchy across evaluation settings. These findings underscore that current benchmarks overestimate true reasoning abilities and highlight the critical need for cognitively diverse evaluations to guide future LLM development.
