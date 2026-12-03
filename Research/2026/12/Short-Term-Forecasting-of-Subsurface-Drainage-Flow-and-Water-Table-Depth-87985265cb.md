---
title: "Short-Term Forecasting of Subsurface Drainage Flow and Water-Table Depth Using Deep Learning"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 62
published: "2026-12-03T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.03060"
tags: ["LSTM", "地下排水", "水位预测"]
---

# Short-Term Forecasting of Subsurface Drainage Flow and Water-Table Depth Using Deep Learning

用LSTM预测农田地下排水流量与水位，多数指标优于过程模型DRAINMOD。

[阅读原文](https://arxiv.org/abs/2612.03060)

## 内容

arXiv:2612.03060v1 Announce Type: cross
Abstract: Accurate short-term forecasting of agricultural subsurface drainage flow and water-table depth (WTD) can support adaptive water management. This study developed and evaluated a long short-term memory (LSTM)-based deep neural network (DNN) for 1-, 3-, and 7-day prediction of flow and WTD under free and controlled drainage conditions using meteorological information and field observations from four southeastern Michigan fields. Performance was evaluated through cross-validation using observed future weather inputs and compared with the process-based DRAINMOD model. Direct multi-horizon and sliding DNN formulations achieved comparable accuracy under ideal conditions, while maximum mean discrepancy regularization improved average DNN performance. The DNN generally outperformed DRAINMOD, particularly for WTD. Mean Nash-Sutcliffe efficiency (NSE) and Kling-Gupta efficiency (KGE) for WTD ranged from 0.70-0.91 and 0.83-0.92 for DNN and 0.29-0.60 and 0.57-0.76 for DRAINMOD, respectively. For flow, mean NSE and KGE ranges were 0.64-0.78 and 0.68-0.75 for DNN and 0.58-0.71 and 0.54-0.70 for DRAINMOD, respectively. Weather forecast uncertainty reduced performance, particularly for sliding prediction and longer horizons, whereas noise-augmented training improved resilience. With two years of observations, allocating more data to training generally improved performance. Pooling data across fields further improved predictions, approaching the performance of field-specific models trained on longer records. Overall, multi-field learning and noise-augmented training improved robustness to data scarcity and forecast uncertainty, supporting adaptive drainage management.
