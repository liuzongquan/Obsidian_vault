---
title: "Detecting Churn Intent in Customer Chatbots: Typed Decision Models Compared with Language Models and Trained Classifiers"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 79
published: "2026-11-30T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.35810"
tags: ["流失意图", "决策模型", "聊天机器人"]
---

# Detecting Churn Intent in Customer Chatbots: Typed Decision Models Compared with Language Models and Trained Classifiers

对比16个类型化决策模型、7个提示式语言模型与2个训练分类器在客服流失意图识别上的精度、校准、延迟与成本。

[阅读原文](https://arxiv.org/abs/2611.35810)

## 内容

arXiv:2611.35810v1 Announce Type: new
Abstract: Customers often tell a company's chatbot that they intend to leave. To act on such a message, the chatbot has to recognise the intention and decide whether to respond automatically or to escalate the conversation to a member of staff. This needs a correct label, a confidence score that can be trusted, and an answer that is fast and cheap. Typed decision models are a new class of models for such decisions. They answer a fixed question about a text with a probability for each answer, and their vendors advertise low latency, low prices and calibrated probabilities. We evaluate the flagship typed decision model of every vendor on OpenRouter that accepted our requests, 16 models in total, against seven prompted language models and two classifiers trained on labelled messages. The data are English chatbot messages from a public churn corpus. In this corpus, the same message can signal churn for one provider but not for another: a customer who switches providers is lost to one and gained by the other. We measure discrimination, calibration, the share of messages that can be decided automatically at 95% accuracy, latency and cost, and we analyse the correctness of every decision with mixed-effects logistic regression. The six best typed decision models reach F1 scores of 0.93 to 0.95, as high as the best language model, with similar calibration, and they can decide 96 to 100% of the messages automatically at 95% accuracy. Depending on the model, a typical decision takes 0.26 to 0.60 seconds, and a decision costs at most one fourteenth of what the best language model charges. Quality varies widely between vendors, however. Some typed decision models are open language models that were fine-tuned for decisions. On the messages that signal churn for one provider but not for another, these models tend to be less accurate than the language models they were built from.
