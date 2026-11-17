---
title: "Different Timescales, Different Signals: Multimodal Landmark-Visibility Prediction in a Long-Term Webcam Network"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 70
published: "2026-11-17T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.18707"
tags: ["可见度预测", "多模态预测", "摄像头网络"]
---

# Different Timescales, Different Signals: Multimodal Landmark-Visibility Prediction in a Long-Term Webcam Network

用一年期富士山网络摄像头与气象数据揭示景区可见度预测的时间尺度层级，指出宽松划分会高估多日性能。

[阅读原文](https://arxiv.org/abs/2611.18707)

## 内容

arXiv:2611.18707v1 Announce Type: new
Abstract: Scenic visibility is not a single forecasting problem: planning a trip months ahead, deciding whether to go outside today, and judging whether tomorrow will be clear rely on different information. Using a year-scale multimodal archive of Mount Fuji webcams and meteorological observations, we identify a clear hierarchy across timescales. Seasonal climatology provides useful long-range guidance, webcam imagery is the strongest same-day observation (AUC 0.95), and the numerical forecast valid on the target day carries most of the day-specific signal one to three days ahead. Revealing this hierarchy requires evaluation that respects the dependence among cameras observing the same regional weather state: permissive splits substantially overstate multi-day performance, while date-grouped and forward-in-time evaluation reduce the apparent contribution of the current scene and current weather. On 6,575 camera-days, the current visual summary provides no measurable one-day gain once the target-day forecast is available. The remaining opportunity lies at shorter horizons, where the present visual representation discards cloud geometry and motion. These results recast scenic visibility prediction as a multi-timescale sensing problem rather than a single multimodal forecasting task.
