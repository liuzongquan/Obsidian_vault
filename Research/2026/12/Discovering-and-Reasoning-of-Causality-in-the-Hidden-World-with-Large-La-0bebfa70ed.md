---
title: "Discovering and Reasoning of Causality in the Hidden World with Large Language Models"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 81
published: "2026-12-02T13:00:00+08:00"
link: "https://arxiv.org/abs/2402.03941"
tags: ["COAT", "因果发现", "隐变量"]
---

# Discovering and Reasoning of Causality in the Hidden World with Large Language Models

COAT利用LLM提出可测量变量并迭代反馈，从非结构化数据发现隐变量与因果图。

[阅读原文](https://arxiv.org/abs/2402.03941)

## 内容

arXiv:2402.03941v5 Announce Type: replace-cross
Abstract: Revealing hidden causal variables alongside the underlying causal mechanisms is essential to the development of science. Despite the progress in the past decades, existing practice in causal discovery (CD) heavily relies on high-quality measured variables, which are usually given by human experts. In fact, the lack of well-defined high-level variables behind unstructured data has been a longstanding roadblock to a broader real-world application of CD. This procedure can naturally benefit from an automated process that can suggest potential hidden variables in the system. Interestingly, Large language models (LLMs) are trained on massive observations of the world and have demonstrated great capability in processing unstructured data. To leverage the power of LLMs, we develop a new framework termed Causal representatiOn AssistanT (COAT) that incorporates the rich world knowledge of LLMs to propose useful measured variables for CD with respect to high-value target variables on their paired unstructured data. Instead of directly inferring causality with LLMs, COAT constructs feedback from intermediate CD results to LLMs to refine the proposed variables. Given the target variable and the paired unstructured data, we first develop COAT-MB that leverages the predictivity of the proposed variables to iteratively uncover the Markov Blanket of the target variable. Built upon COAT-MB, COAT-PAG further extends to uncover a more complete causal graph, i.e., Partial Ancestral Graph, by iterating over the target variables and actively seeking new high-level variables. Moreover, the reliable CD capabilities of COAT also extend the debiased causal inference to unstructured data by discovering an adjustment set. We establish theoretical guarantees for the CD results and verify their efficiency and reliability across realistic benchmarks and real-world case studies.
