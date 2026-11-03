---
title: "TRUCO: A Scalable Lock-Free Algorithm for Parallel Contour Extraction"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 75
published: "2026-11-03T13:00:00+08:00"
link: "https://arxiv.org/abs/2610.37297"
tags: ["TRUCO", "轮廓提取", "无锁并行"]
---

# TRUCO: A Scalable Lock-Free Algorithm for Parallel Contour Extraction

提出TRUCO多核无锁轮廓提取算法，输出与Suzuki-Abe一致并实现数倍加速。

[阅读原文](https://arxiv.org/abs/2610.37297)

## 内容

arXiv:2610.37297v2 Announce Type: replace
Abstract: Extracting closed pixel contours from a binary image, together with the hierarchy that records which contours enclose which, is a basic step in many computer vision pipelines, from fiducial marker detection to the vectorization of segmentation masks. The reference algorithm, by Suzuki and Abe, is inherently sequential: each contour is found by a raster scan that depends on the labels left by all previous contours, and its parent is obtained from the last contour met by the scan. This paper presents TRUCO (Threaded Raster Unrestricted Contour Ownership), a multi-core algorithm that returns exactly the output of Suzuki--Abe (the same contours, in the same order, with the same hierarchy) without locks, read-modify-write operations or a stitching phase. The method rests on two ideas. First, the image is divided into horizontal stripes, one per thread, and two rules, row-local writes and geometric contour ownership, let each thread trace complete contours independently of the others. Second, the tracing of the contours is separated from the computation of the hierarchy, which is recovered afterwards from one reference per contour; the trace therefore stores no contour numbers in the label image, which also makes it more efficient than that of the original algorithm when a single thread is used. We prove that the output is deterministic and identical to that of Suzuki--Abe, and that the algorithm is free of data races. Experiments on synthetic images, high-resolution photographs and segmentation masks, on a desktop and a server CPU, show that TRUCO scales with the number of threads and is several times faster than the fastest sequential methods, with and without the hierarchy. With a single thread, it is already faster than Suzuki--Abe.
