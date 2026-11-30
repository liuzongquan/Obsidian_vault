---
title: "Dataset-overlap: check how much of one dataset is already in another, locally or in the browser"
source: "Hugging Face Forums"
category: "英文社区"
score: 73
published: "2026-11-30T19:03:23+08:00"
link: "https://discuss.huggingface.co/t/dataset-overlap-check-how-much-of-one-dataset-is-already-in-another-locally-or-in-the-browser/192883"
tags: ["dataset-overlap", "MinHash", "数据集去重"]
---

# Dataset-overlap: check how much of one dataset is already in another, locally or in the browser

开发者发布浏览器端Space，用MinHash+LSH与签名模式检测两个数据集的精确重复与近重复比例。

[阅读原文](https://discuss.huggingface.co/t/dataset-overlap-check-how-much-of-one-dataset-is-already-in-another-locally-or-in-the-browser/192883)

## 内容

I built a small open-source Space for a question I kept hitting with datasets: how much of set A is already in set B?

Two common cases:

* You are considering a new corpus, but you cannot (or should not) inspect the seller’s records, and a sample will not tell you the overlap with what you already have.
* You are training on one split and evaluating on another, and you want a first check for exact copies and light edits leaking across the split.

The Space runs entirely in the browser (Pyodide). Files are not uploaded.

What it measures:

* Exact duplicates, after Unicode NFKC, case folding, punctuation stripping, and whitespace collapse.
* Near-duplicates via MinHash over character 5-grams (or word n-grams) and LSH, default Jaccard threshold 0.8.
* A pooled, dataset-level Jaccard and containment estimate.

All of those are reported in both directions, because “how much of A is in B” and “how much of B is in A” are usually different.

It also has a signature mode for when the two files cannot sit on the same machine. The two sides agree on a salt out of band, each builds a signature file locally (salted record hashes, per-record MinHash, pooled MinHash), and they compare only those files. I want to be explicit about the limits: this is not encryption. Anyone who has the salt can test guesses against the file. A leaked salt and signature together are sensitive. Use a fresh salt each time.

The tool will not tell you that two corpora cover the same topics, will not price a dataset, and will not predict model lift. It is a first filter for surface-level overlap.

Space: [dataset-overlap - a Hugging Face Space by JimmyParker-Verycore](https://huggingface.co/spaces/JimmyParker-Verycore/dataset-overlap)

I am Jimmy, founder of Verycore (<https://verycore.io/>). I am building a broader due diligence product around semantic coverage without exchanging records. This Space is intentionally the simpler, open piece: hashes and MinHash only. Feedback on the method, the threshold defaults, or failure cases is very welcome.

1 post - 1 participant

[Read full topic](https://discuss.huggingface.co/t/dataset-overlap-check-how-much-of-one-dataset-is-already-in-another-locally-or-in-the-browser/192883)
