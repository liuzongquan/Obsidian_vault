---
title: "Introducing TimesFM 3.0 with multivariate time-series forecasting in BigQuery"
source: "Google Cloud Blog"
category: "综合"
score: 85
published: "2026-10-13T00:00:00+08:00"
link: "https://cloud.google.com/blog/products/data-analytics/bigquery-timesfm-3-0-with-multivariate-time-series-forecasting/"
tags: ["TimesFM 3.0", "多变量预测", "BigQuery"]
---

# Introducing TimesFM 3.0 with multivariate time-series forecasting in BigQuery

Google Research发布3.3亿参数TimesFM 3.0，在BigQuery中实现原生多变量时序零样本预测并登顶三大榜单。

[阅读原文](https://cloud.google.com/blog/products/data-analytics/bigquery-timesfm-3-0-with-multivariate-time-series-forecasting/)

## 内容

### **Overview**

Since introducing zero-shot time-series forecasting in BigQuery with [AI.FORECAST](https://docs.cloud.google.com/bigquery/docs/reference/standard-sql/bigqueryml-syntax-ai-forecast) — initially powered by TimesFM 2.0 and later upgraded to TimesFM 2.5 — you have been able to generate forecasts directly in SQL without training or managing custom models. However, up until TimesFM 2.5, these foundation models were limited to univariate forecasting, predicting future values from the history of a single time series alone. In practice, most real-world forecasting problems are multivariate, where related targets and external drivers like weather, promotions, and holidays jointly shape future outcomes.

Today, we are thrilled to announce the preview of TimesFM 3.0 in BigQuery. Developed by Google Research, [TimesFM 3.0](https://research.google/blog/timesfm-3-a-zero-shot-foundation-model-for-multivariate-forecasting) is a 330-million parameter state-of-the-art foundation model designed to unlock native multivariate time-series forecasting directly inside BigQuery SQL. TimesFM 3.0 ranks #1 across all three major public time-series leaderboards — GIFT-Eval, FEV-Bench, and TIME — achieving top zero-shot accuracy on both covariate and multivariate forecasting tasks compared to existing foundation models.

Alongside its new multivariate capabilities, TimesFM 3.0 also serves as a drop-in upgrade for univariate forecasting via AI.FORECAST and anomaly detection via [AI.DETECT\_ANOMALIES](https://docs.cloud.google.com/bigquery/docs/reference/standard-sql/bigqueryml-syntax-ai-detect-anomalies). Existing workflows can immediately benefit from higher benchmark accuracy simply by specifying model => 'TimesFM 3.0'.

### **What’s new: Multivariate foundation modeling**

With TimesFM 3.0, BigQuery brings enterprise-grade multivariate modeling into familiar SQL workflows via AI.FORECAST:

|  |  |  |
| --- | --- | --- |
| **Capability** | **TimesFM 2.0 / 2.5** | **TimesFM 3.0** |
| Forecasting scope | Univariate only | Univariate and multivariate |
| Target columns | Single target | Single or multiple targets |
| Covariate columns with past-only values | Not supported | Supported |
| Covariate columns with past and future values | Not supported | Supported |

#### Multivariate forecasting with BigQuery SQL

To see how these capabilities work together, let’s forecast daily commuter (subscriber\_trips) and leisure (casual\_trips) bike rides over a seven-day horizon using the NYC Citi Bike public dataset ([bigquery-public-data.new\_york.citibike\_trips](https://console.cloud.google.com/bigquery?ws=!1m5!1m4!4m3!1sbigquery-public-data!2snew_york!3scitibike_trips)).

BigQuery uses a single-table input format for multivariate forecasting that combines two sets of rows:

* **Historical observation rows**: timestamps between start time (2016-01-01) and the forecast cutoff date (2016-06-01), fully populated with target metrics, past covariates, and known future covariates
* **Future horizon rows**: timestamps across the seven-day forecast horizon (2016-06-01 to 2016-06-07) populated with known future covariates, while target columns and past-only covariates are set to NULL

code\_block
:   <ListValue: [StructValue([('code', "WITH data AS (\r\n SELECT\r\n DATE(starttime) AS date,\r\n IF(MIN(starttime) < '2016-06-01', COUNTIF(usertype = 'Subscriber'), NULL) AS subscriber\_trips,\r\n IF(MIN(starttime) < '2016-06-01', COUNTIF(usertype = 'Customer'), NULL) AS casual\_trips,\r\n IF(MIN(starttime) < '2016-06-01', AVG(tripduration / 60.0), NULL) AS avg\_duration\_min,\r\n IF(EXTRACT(DAYOFWEEK FROM MIN(starttime)) IN (1, 7), 1.0, 0.0) AS is\_weekend\r\n FROM `bigquery-public-data.new\_york.citibike\_trips`\r\n WHERE starttime >= '2016-01-01' AND starttime < '2016-06-08'\r\n GROUP BY date\r\n)\r\nSELECT\r\n \*\r\nFROM\r\n AI.FORECAST(\r\n TABLE data,\r\n MODEL => 'TimesFM 3.0',\r\n TIMESTAMP\_COL => 'date',\r\n TARGET\_COLS => ['subscriber\_trips', 'casual\_trips'],\r\n PAST\_COVARIATE\_COLS => ['avg\_duration\_min'],\r\n FUTURE\_COVARIATE\_COLS => ['is\_weekend']\r\n );"), ('language', ''), ('caption', <wagtail.rich\_text.RichText object at 0x7f7a098d4a50>)])]>

This query highlights the three multivariate dimensions supported in TimesFM 3.0:

1. **Forecasting correlated targets (**[**target\_cols**](https://docs.cloud.google.com/bigquery/docs/reference/standard-sql/bigqueryml-syntax-ai-forecast#multivariate)**)** Instead of running separate models for each rider segment, passing TARGET\_COLS => ['subscriber\_trips', 'casual\_trips'] forecasts both metrics jointly in a single call. TimesFM 3.0 captures the cross-series dynamics between commuter and casual riders — such as shared weather sensitivity and diverging weekend ridership patterns.
2. **Using past covariates (**[**past\_covariate\_cols**](https://docs.cloud.google.com/bigquery/docs/reference/standard-sql/bigqueryml-syntax-ai-forecast#multivariate)**)** Some signals can only be observed historically and are not known in advance, such as average ride duration (avg\_duration\_min), historical foot traffic, or unplanned service disruptions. Passing PAST\_COVARIATE\_COLS => ['avg\_duration\_min'] (with future horizon rows set to NULL) gives the model historical context to distinguish temporary shocks from underlying trends without requiring future values for that feature.
3. **Using future covariates (**[**future\_covariate\_cols**](https://docs.cloud.google.com/bigquery/docs/reference/standard-sql/bigqueryml-syntax-ai-forecast#multivariate)**)** Other external drivers are known ahead of time across both the historical window and the forecast horizon — such as weekends (is\_weekend), holidays, or scheduled promotions. Passing FUTURE\_COVARIATE\_COLS => ['is\_weekend'] (populated across all rows through 2016-06-07) allows TimesFM 3.0 to condition its seven-day predictions directly on upcoming calendar events.

#### Understanding the output

The function returns structured predictions for each target column specified in target\_cols. For each column in target\_cols, AI.FORECAST returns a struct containing the point forecast (value) and the lower and upper prediction interval bounds:

|  |  |  |  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| **date** | **subscriber\_ trips.value** | **subscriber\_trips.prediction\_ interval\_lower\_bound** | **subscriber\_trips.prediction\_ interval\_upper\_bound** | **casual\_trips.value** | **casual\_trips.prediction\_ interval\_lower\_bound** | **casual\_trips.prediction\_ interval\_upper\_bound** | **time\_series\_type** | **confidence\_level** | **ai\_forecast\_status** |
| 2016-06-01 00:00:00 UTC | 44699.64 | 32590.76 | 55723.44 | 4581.32 | 1727.91 | 9189.31 | forecast | 0.95 |  |
| 2016-06-02 00:00:00 UTC | 44611.75 | 30413.05 | 57209.19 | 4647.17 | 1466.23 | 10273.55 | forecast | 0.95 |  |
| 2016-06-03 00:00:00 UTC | 41379.15 | 26218.65 | 54940.09 | 5341.36 | 1568.23 | 11805.86 | forecast | 0.95 |  |
| 2016-06-04 00:00:00 UTC | 30164.34 | 14266.43 | 45075.92 | 9097.74 | 2558.27 | 18452.52 | forecast | 0.95 |  |
| 2016-06-05 00:00:00 UTC | 26727.27 | 10101.44 | 42239.33 | 8398.50 | 1692.15 | 17768.99 | forecast | 0.95 |  |
| 2016-06-06 00:00:00 UTC | 36713.84 | 19493.00 | 52679.59 | 4723.08 | 400.08 | 11710.73 | forecast | 0.95 |  |
| 2016-06-07 00:00:00 UTC | 39749.97 | 22157.42 | 56119.86 | 4180.97 | 95.70 | 10845.74 | forecast | 0.95 |  |

### **TimesFM 3.0 in BigQuery Conversational Analytics**

You can also run multivariate forecasts using natural language in BigQuery Conversational Analytics. On the same [bigquery-public-data.new\_york.citibike\_trips](https://console.cloud.google.com/bigquery?ws=!1m5!1m4!4m3!1sbigquery-public-data!2snew_york!3scitibike_trips) dataset, you can simply ask "Forecast both daily subscriber and casual trips for June 1–7, 2016 using two month historical data, with average trip duration as a past covariate and weekend indicator as a future covariate." Conversational Analytics automatically generates and executes the underlying AI.FORECAST query with TimesFM 3.0, returning a summary of the results, interactive forecast charts with prediction intervals for each target, and key forecast insights.

![timesfm_3_in_ca_2](https://storage.googleapis.com/gweb-cloudblog-publish/original_images/timesfm_3_in_ca_2.gif)

Multivariate forecasting with TimesFM 3.0 in BigQuery Conversational Analytics, generating 7-day predictions, interactive charts, and insights from a natural-language prompt.

### **Summary and next steps**

With native multivariate support in TimesFM 3.0, BigQuery brings state-of-the-art foundation model forecasting to complex, interconnected enterprise datasets without requiring data movement, custom feature engineering pipelines, or dedicated model hosting infrastructure.

To start forecasting with TimesFM 3.0 in BigQuery:

* Read the Google Research [blog post](https://research.google/blog/timesfm-3-a-zero-shot-foundation-model-for-multivariate-forecasting) to learn more about the TimesFM 3.0 model architecture and capabilities.
* Explore the BigQuery [TimesFM](https://docs.cloud.google.com/bigquery/docs/timesfm-model) documentation.
* Follow the step-by-step multivariate forecasting [tutorial](https://docs.cloud.google.com/bigquery/docs/timesfm-multivariate-multi-time-series-forecasting-tutorial).
* Try [AI.FORECAST](https://docs.cloud.google.com/bigquery/docs/reference/standard-sql/bigqueryml-syntax-ai-forecast) with `model => 'TimesFM 3.0'` directly in the BigQuery Studio SQL workspace.
* Try [AI.DETECT\_ANOMALIES](https://docs.cloud.google.com/bigquery/docs/reference/standard-sql/bigqueryml-syntax-ai-detect-anomalies) with `model => 'TimesFM 3.0'` for univariate time series anomaly detection in BigQuery.
* Try [AI.EVALUATE](https://docs.cloud.google.com/bigquery/docs/reference/standard-sql/bigqueryml-syntax-ai-evaluate) with `model => 'TimesFM 3.0'` for univariate time series evaluation in BigQuery.
