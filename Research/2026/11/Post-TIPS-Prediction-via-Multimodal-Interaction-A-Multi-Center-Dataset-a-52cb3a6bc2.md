---
title: "Post-TIPS Prediction via Multimodal Interaction: A Multi-Center Dataset and Framework for Survival, Complication, and Portal Pressure Assessment"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 74
published: "2026-11-30T13:00:00+08:00"
link: "https://arxiv.org/abs/2510.10464"
tags: ["MultiTIPS", "TIPS预后", "多模态"]
---

# Post-TIPS Prediction via Multimodal Interaction: A Multi-Center Dataset and Framework for Survival, Complication, and Portal Pressure Assessment

发布首个TIPS预后多中心数据集并提出多模态框架，联合预测生存、门脉压力梯度与肝性脑病。

[阅读原文](https://arxiv.org/abs/2510.10464)

## 内容

arXiv:2510.10464v2 Announce Type: replace
Abstract: Transjugular intrahepatic portosystemic shunt (TIPS) is an established procedure for portal hypertension, which provides variable survival outcomes and leads to frequent overt hepatic encephalopathy (OHE), indicating the necessity of accurate preoperative prognostic modeling. Current studies typically build machine learning models from preoperative computed tomography (CT) images or clinical characteristics, but face three key challenges: (1) labor-intensive region-of-interest (ROI) annotation, (2) poor reliability and generalizability of unimodal methods, and (3) incomplete assessment from single-endpoint prediction. Moreover, the lack of publicly accessible datasets constrains its research. Therefore, we present MultiTIPS, the first public multi-center dataset for TIPS prognosis, and propose a novel multimodal prognostic framework, comprising three core modules: (1) Dual-option segmentation, which integrates semi-supervised and foundation model-based pipelines to achieve robust ROI segmentation under limited annotations and facilitate feature extraction; (2) Multimodal interaction, where multi-grained radiomics attention (MGRA), progressive orthogonal disentanglement (POD), and clinically guided prognostic enhancement (CGPE) are integrated to enable cross-modal feature interaction and complementary representation, thus improving model accuracy and robustness; (3) Multi-task prediction, where a staged training strategy is used to perform stable optimization of survival, portal pressure gradient (PPG), and OHE prediction for comprehensive prognostic assessment. Extensive experiments on MultiTIPS demonstrate the superiority of the proposed method over state-of-the-art approaches, along with cross-domain generalization and interpretability, indicating its promise for clinical application. The dataset and code are available at https://github.com/djh-dzxw/TIPS\_master.
