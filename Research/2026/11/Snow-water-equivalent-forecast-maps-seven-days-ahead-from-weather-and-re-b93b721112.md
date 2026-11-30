---
title: "Snow water equivalent forecast maps seven days ahead from weather and remote sensing"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 78
published: "2026-11-30T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.34970"
tags: ["SWE", "图卷积", "遥感预报"]
---

# Snow water equivalent forecast maps seven days ahead from weather and remote sensing

用软约束混合邻接图卷积预测雪水当量，11006个留出站点日RMSE降低20.7%。

[阅读原文](https://arxiv.org/abs/2611.34970)

## 内容

arXiv:2611.34970v1 Announce Type: cross
Abstract: Operational snow water equivalent (SWE) maps guide water management, yet grid cells without ground stations lack the private pillow history that station models exploit. This study trains a soft constrained mix adjacency graph convolutional network on 49 SNOw TELemetry pillows. On each forecast date the network takes one feature vector of length 52 per pillow from information known by the end of that day, including up to 21 days of pillow and weather history, neighbour SWE, terrain, snow index, and forecast date priors, then emits one pillow forecast and one regional map for SWE on the target date seven days ahead, the calendar day the forecast is for. Fitting prepares the model for those cells by hiding pillow SWE history, blanking nearby pillow groups, scoring temporary locations without ground stations, and raising loss weight at isolated pillows. Snow Data Assimilation System (SNODAS) and University of Arizona (UA) analyses never enter as inputs. Sixteen pillows and four winters are withheld from fitting. On 11006 held pillow days RMSE is 0.936 inches versus the seasonal change prior at 1.181 inches, a relative RMSE gain of 20.7 percent. Maps compare the forecast with SNODAS and UA for mountain versus desert structure.
