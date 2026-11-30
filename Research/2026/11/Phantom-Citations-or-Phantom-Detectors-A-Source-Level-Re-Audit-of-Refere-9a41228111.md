---
title: "Phantom Citations or Phantom Detectors? A Source-Level Re-Audit of Reference Integrity in AI Survey Papers"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 78
published: "2026-11-30T13:00:00+08:00"
link: "https://arxiv.org/abs/2601.17431"
tags: ["引用审计", "幻觉引用", "LLM综述"]
---

# Phantom Citations or Phantom Detectors? A Source-Level Re-Audit of Reference Integrity in AI Survey Papers

重审50篇LLM综述引用，发现仅0.14%为伪造，原17%幻影率多由审计流程造成。

[阅读原文](https://arxiv.org/abs/2601.17431)

## 内容

arXiv:2601.17431v2 Announce Type: replace-cross
Abstract: Version 1 of this preprint reported that 17.0% of citations in 50 recent survey papers on large language models (LLMs) could not be resolved, and read this "Phantom Rate" as evidence of endemic metadata hallucination. A re-examination showed that the figure was produced largely by the audit pipeline. We re-audited the same 50 arXiv surveys, reading each bibliography from the LaTeX source instead of PDF text, and checked all 9,281 references against the DOI system, arXiv, Crossref and OpenAlex under a scheme that never counts a failed lookup as non-existence; unresolved and partially matched references were searched again with author comparison and adjudicated by hand. Four errors in version 1 account for its headline result: a greedy DOI pattern that captured text beyond valid identifiers, an extraction step that recovered no citations from 16 of the 50 papers, per-paper statistics that cannot be reproduced, and a study period reported as 16 months that spans four and a half. Of the 939 citations version 1 classified as phantoms, none corresponds to a fabricated reference. The source-level audit finds 13 fabricated references among 9,012 checkable references (0.14%; 95% CI 0.08-0.25%). Nine are chimeric: they attach a real work's subject, in two cases with its correct arXiv identifier, to invented authors and an altered title or venue. Eleven occur in two papers, and nine in papers from which version 1 extracted no citations. PDF-based audits can overstate reference fabrication by two orders of magnitude; the fabrication that does occur can pass title- and identifier-based checks, and automated author comparison flagged only two of nine chimeras.
