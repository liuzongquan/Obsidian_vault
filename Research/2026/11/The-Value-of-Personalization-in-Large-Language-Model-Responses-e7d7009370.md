---
title: "The Value of Personalization in Large Language Model Responses"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 75
published: "2026-11-30T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.37536"
tags: ["个性化路由", "用户偏好", "模型路由"]
---

# The Value of Personalization in Large Language Model Responses

估计用户偏好以评估模型路由，结合提示与用户偏好的路由器预测胜率65%，显著高于仅用提示的54%，且能选中基准分数更低的模型。

[阅读原文](https://arxiv.org/abs/2611.37536)

## 内容

arXiv:2611.37536v1 Announce Type: new
Abstract: We measure the benefits of matching large language model (LLM) responses to users and prompts. To do so, we estimate user preferences and use them to evaluate routing strategies. Against always serving the single model with the highest average utility, a router using both the prompt and the user's preferences attains a 65% predicted win rate, versus 54% for a router using the prompt alone, so most of the gain comes from knowing the user. These routers choose among already-generated responses; picking a model before generation performs worse, since it requires predicting each model's response. Steering the baseline model by stating a user's preferences in its prompt performs about as well as personalized routing, and combining routing with steering performs even better. The router that knows the user achieves these gains while selecting models with lower average benchmark scores. Because users have heterogeneous preferences over responses, routing across diverse models creates value that benchmark rankings miss.
