---
title: "FOLBench: A Logic-Grounded Evaluation Suite for Evaluating Open-Ended Responses using Graph-Based Semantic Metrics on First-Order Logic form of Natural Language"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 78
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.38479"
tags: ["FOLBench", "一阶逻辑", "开放式评测"]
---

# FOLBench: A Logic-Grounded Evaluation Suite for Evaluating Open-Ended Responses using Graph-Based Semantic Metrics on First-Order Logic form of Natural Language

发布FOLBench，将自然语言转为一阶逻辑后用图语义指标评测开放式回答，并开源量化的小翻译模型。

[阅读原文](https://arxiv.org/abs/2611.38479)

## 内容

arXiv:2611.38479v1 Announce Type: new
Abstract: Evaluating open-ended responses from humans or large language models (LLMs) remains a fundamental challenge. Existing metrics ranging from BLEU and ROUGE to embedding-based similarity and LLM-as-a-judge struggle to capture logical fidelity, structural consistency, and semantic entailment. The outcome of this paper entails FOLBench, a logic-grounded evaluation suite that consists of graph-based metrics built from parsing the First-Order Logic (FOL) translated from Natural Language (NL). The suite of symmetric metrics and its composition compares the First-Order Logic forms of candidate Natural Language and gold references. FOLBench provides interpretable, deterministic, verifiable, and compositional evaluation signals. A parameter efficient fine-tuned small language model is also shared to facilitate translations from Natural Language (NL) to First-Order Logic (FOL). In addition, this fine-tuned language model is quantized using AWQ quantization method, thereby minimizes the high VRAM requirement to generate First-Order Logic. Experiments show that FOLBench exposes reasoning failures invisible to existing metrics and correlates strongly with expert human judgments. The evaluation suite is available as pip package, and the source code is open to further contribution and reproducibility at GitHub (https://github.com/gosuddin/folbench). The fine-tuned models are hosted at HuggingFace space (https://huggingface.co/gosuddin).
