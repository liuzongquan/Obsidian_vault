---
title: "Crop Yield Prediction Using Regression Models: A Comparative Evaluation of Model Performance"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 70
published: "2026-10-28T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.37022"
tags: ["作物产量", "回归模型", "随机森林"]
---

# Crop Yield Prediction Using Regression Models: A Comparative Evaluation of Model Performance

比较五种回归模型预测作物产量，线性回归与Lasso在80:20和70:30划分下测试R²约0.913，随机森林训练测试差距较大。

[阅读原文](https://arxiv.org/abs/2610.37022)

## 内容

arXiv:2610.37022v1 Announce Type: cross
Abstract: Reliable crop-yield prediction can support agricultural planning and resource allocation. This study evaluates five regression models for predicting crop yield from environmental, crop-related, and agricultural management variables. The dataset initially contained 1,000,000 observations and ten variables, with 231 observations having negative target values removed during preprocessing. Categorical variables were represented using one-hot encoding, and Boolean variables were converted into binary values. The models considered were multiple linear regression (LR), random-forest regression (RF), decision-tree regression (DT), ridge regression, and lasso regression. Their performance was evaluated using 80:20 and 70:30 training-testing splits based on the coefficient of determination (R-squared), mean squared error (MSE), and root mean squared error (RMSE). Applying an 80:20 split, LR achieved a test R-squared of approximately 0.9130 and a test RMSE of 0.5008. Applying a 70:30 split, lasso regression yielded the highest test R-squared (approximately 0.9131) and the lowest test RMSE (approximately 0.5008), with performance almost identical to LR and ridge regression. DT also showed improved test performance under the 70:30 split, whereas RF exhibited a substantial gap between training and testing performance. These results indicate that the evaluated linear regression model provides competitive baselines for this dataset. Further experimentation, including validation testing, will help determine the models' performance and predictability.
