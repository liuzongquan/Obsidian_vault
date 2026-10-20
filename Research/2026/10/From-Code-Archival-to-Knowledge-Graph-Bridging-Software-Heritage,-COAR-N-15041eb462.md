---
title: "From Code Archival to Knowledge Graph: Bridging Software Heritage, COAR Notify and Wikidata"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 65
published: "2026-10-20T12:00:00+08:00"
link: "https://arxiv.org/abs/2609.21667"
tags: ["SWH", "Wikidata", "论文代码关联"]
---

# From Code Archival to Knowledge Graph: Bridging Software Heritage, COAR Notify and Wikidata

构建Software Heritage、COAR Notify与Wikidata的论文-代码关联管道，发布4397对数据与应用配置。

[阅读原文](https://arxiv.org/abs/2609.21667)

## 内容

arXiv:2609.21667v2 Announce Type: replace-cross
Abstract: Software is a first-class scientific object, yet validated links between source code and the scholarly record remain largely absent from the Linked Open Data (LOD) cloud, isolating archived artefacts from semantic discovery. This paper presents an end-to-end reconciliation pipeline that harvests, validates, and models publication-to-repository pairs from sources where the link between a paper and its source code is explicit and editorially verified: the software-centric journals JOSS, SoftwareX, and IPOL, together with the reproducibility reports of the SIGMOD Availability and Reproducibility Initiative (ARI). This yields a curated corpus of 4,397 $\langle$DOI, repository-URL$\rangle$ pairs. We design two distinct application profiles grounded in Wikidata classes (one for scholarly articles, one for software instances) aligned with the schema.org and CodeMeta vocabularies. This architectural separation enables rule-based reconciliation at two granularities: lightweight, inline publication references or standalone, first-class Wikidata software nodes equipped with SWHIDs, Software Heritage's content-addressed identifiers. A read-only lookup against Wikidata shows that only 82 of the harvested repositories were already modelled there; human-reviewed batches have since created 4{,}182 new software items cross-linked to their articles. We further show that payloads of the emerging COAR Notify protocol, an external effort we do not develop, map natively onto our input format, so the same backend could later serve a live enrichment stream. Our core contribution is a pair of application profiles that turn Wikidata into a connector between the scholarly record and archived source code; we openly release all code, application profiles, and harvested datasets.
