---
title: "Introducing Five Machine Learning Benchmark Datasets from BhinnekaAI"
source: "Hugging Face Forums"
category: "英文社区"
score: 70
published: "2026-10-29T19:21:22+08:00"
link: "https://discuss.huggingface.co/t/introducing-five-machine-learning-benchmark-datasets-from-bhinnekaai/191205"
tags: ["异常检测", "基准数据集", "BhinnekaAI"]
---

# Introducing Five Machine Learning Benchmark Datasets from BhinnekaAI

BhinnekaAI在Hugging Face发布五个表格异常检测基准数据集，覆盖信用卡欺诈、网络入侵、患者筛查等场景。

[阅读原文](https://discuss.huggingface.co/t/introducing-five-machine-learning-benchmark-datasets-from-bhinnekaai/191205)

## 内容

Hi everyone! ![:waving_hand:](https://emoji.discourse-cdn.com/apple/waving_hand.png?v=15 ":waving_hand:")

I’ve published five tabular datasets under **BhinnekaAI** on Hugging Face, covering different domains and anomaly detection challenges.

Rather than focusing only on obvious outliers, these datasets are designed around more subtle patterns where anomalous samples may remain within normal feature ranges but violate deeper relationships in the data.

### :bar_chart: The Datasets

**1. FRD — Credit Card Fraud Simulator**  
![:credit_card:](https://emoji.discourse-cdn.com/apple/credit_card.png?v=15 ":credit_card:") [Explore the dataset](https://huggingface.co/datasets/BhinnekaAI/TSB-Fraud-Tabular)

Simulates credit card transactions with fraudulent samples hidden within normal feature ranges. The challenge is identifying broken multivariate relationships between transaction amounts, account balances, and daily activity.

**2. NET — Network Intrusion Logs**  
![:globe_with_meridians:](https://emoji.discourse-cdn.com/apple/globe_with_meridians.png?v=15 ":globe_with_meridians:") [Explore the dataset](https://huggingface.co/datasets/BhinnekaAI/MNT-Log-Traffic)

Represents network traffic with multiple clusters of normal activity. Simulated cyberattacks are placed near narrow gaps between normal clusters, challenging models to detect subtle spatial and local-density anomalies.

**3. MED — Patient Biomarker Screening**  
![:hospital:](https://emoji.discourse-cdn.com/apple/hospital.png?v=15 ":hospital:") [Explore the dataset](https://huggingface.co/datasets/BhinnekaAI/CLB-Patient-Screening)

Models multivariate blood biomarker profiles with normal covariance structures. Anomalies are represented through changes in the orientation of the underlying multivariate structure.

**4. IOT — Sensor Anomaly**  
![:satellite_antenna:](https://emoji.discourse-cdn.com/apple/satellite_antenna.png?v=15 ":satellite_antenna:") [Explore the dataset](https://huggingface.co/datasets/BhinnekaAI/IMC-Sensor-Telemetry)

Simulates industrial machine telemetry with nonlinear harmonic patterns. Mechanical anomalies are introduced through phase shifts while keeping individual feature values within their normal amplitude ranges.

**5. LOG — Supply Chain Inventory Audit**  
![:package:](https://emoji.discourse-cdn.com/apple/package.png?v=15 ":package:") [Explore the dataset](https://huggingface.co/datasets/BhinnekaAI/ESCL-Logistics-Audit)

Represents high-dimensional logistics records with irrelevant noise. Hidden audit discrepancies, such as inventory inconsistencies and cost inflation, challenge models to identify meaningful anomalies among distracting features.

### :bullseye: Why These Datasets?

The goal is to explore how machine learning models handle different types of subtle anomalies across financial, cybersecurity, biological, industrial, and logistical data.

These datasets may be useful for experimenting with unsupervised anomaly detection, comparing baseline algorithms, and studying the limitations of different scoring approaches.

I’d appreciate feedback from the community:

* Which dataset presents the most interesting anomaly detection challenge?
* Which unsupervised methods would you recommend benchmarking against these datasets?
* What additional evaluation scenarios would make this collection more useful for research?

Explore the full collection:  
![:hugs:](https://emoji.discourse-cdn.com/apple/hugs.png?v=15 ":hugs:") [BhinnekaAI (BhinnekaAI)](https://huggingface.co/BhinnekaAI)

Thanks for checking them out! Feedback and contributions are welcome.

#MachineLearning #AnomalyDetection [![:hugs:](https://emoji.discourse-cdn.com/apple/hugs.png?v=15 ":hugs:")Datasets](https://discuss.huggingface.co/c/datasets/10) #OpenScience

1 post - 1 participant

[Read full topic](https://discuss.huggingface.co/t/introducing-five-machine-learning-benchmark-datasets-from-bhinnekaai/191205)
