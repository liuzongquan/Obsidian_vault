---
title: "Random vs scaffold splits: single-seed baselines on 6 chemistry datasets"
source: "Hugging Face Forums"
category: "英文社区"
score: 70
published: "2026-10-23T20:41:16+08:00"
link: "https://discuss.huggingface.co/t/random-vs-scaffold-splits-single-seed-baselines-on-6-chemistry-datasets/190952"
tags: ["scaffold split", "化学数据集", "baseline"]
---

# Random vs scaffold splits: single-seed baselines on 6 chemistry datasets

作者在 6 个化学数据集上给出随机划分与骨架划分的基线对比，显示骨架划分显著降低模型表现。

[阅读原文](https://discuss.huggingface.co/t/random-vs-scaffold-splits-single-seed-baselines-on-6-chemistry-datasets/190952)

## 内容

Random splits can place close analogues in both training and test sets. A Bemis–Murcko split keeps molecules with the same scaffold together, so it tests one form of structural generalization, although Murcko scaffolds are not the same thing as medicinal-chemistry series. Here is how much that changes the same simple baselines on six public datasets.

*Setup: one seed (42), 80/10/10 target proportions, random forest on Morgan radius-2 2048-bit fingerprints unless noted. Point estimates from a single run; test-set sizes differ by dataset.*

| Dataset | Metric | Random split | Scaffold split |
| --- | --- | --- | --- |
| FreeSolv (hydration free energy) | RF RMSE, kcal/mol (lower is better) | 1.82 | 4.95 |
| AqSolDB (aqueous solubility) | RF (Morgan + RDKit 2D), RMSE logS | 0.91 | 1.30 |
| AqSolDB | Ridge (RDKit 2D), RMSE logS | 1.05 | 1.57 |
| B3DB (blood-brain barrier) | BBB+/− ROC-AUC (n test 769 / 782) | 0.965 | 0.817 |
| B3DB | logBB R² (n test on scaffold split 169) | 0.634 | 0.226 |
| PubChem hERG (NCGC qHTS) | inhibitor ROC-AUC | 0.924 | 0.813 |
| QM9 (HOMO–LUMO gap) | RF (200 trees) MAE, eV | 0.275 | 0.324 |
| Biogen ADME | log MDR1-MDCK efflux ratio, R² | 0.41 | 0.34 |

Observations from this run:

* On the 65-molecule FreeSolv scaffold test set, RF RMSE was 4.95 kcal/mol versus 1.97 for FreeSolv’s published GAFF-based calculated values on the same molecules.
* B3DB logBB R² fell from 0.634 to 0.226, while the classification AUC fell from 0.965 to 0.817.
* Biogen MDR1-MDCK efflux R² went from 0.41 to 0.34. Not every Biogen endpoint dropped: HLM and RLM clearance scored slightly higher on the scaffold split.
* These are single-seed numbers; small test sets can move by chance.

Takeaway: report both splits, and choose a validation scheme that matches the intended use.

---

Disclosure: we built these datasets. Dataset cards and 150–200-row samples are in this Hugging Face collection: [woongworks - ML-ready ADMET & chemistry previews - a woongworks Collection](https://huggingface.co/collections/woongworks/woongworks-ml-ready-admet-and-chemistry-previews)

1 post - 1 participant

[Read full topic](https://discuss.huggingface.co/t/random-vs-scaffold-splits-single-seed-baselines-on-6-chemistry-datasets/190952)
