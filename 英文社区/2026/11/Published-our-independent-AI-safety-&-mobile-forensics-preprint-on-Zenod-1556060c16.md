---
title: "Published our independent AI safety & mobile forensics preprint on Zenodo: \"Calibration Without Safety\" (AstroTrust 2.0)"
source: "Hugging Face Forums"
category: "英文社区"
score: 78
published: "2026-11-28T20:31:03+08:00"
link: "https://discuss.huggingface.co/t/published-our-independent-ai-safety-mobile-forensics-preprint-on-zenodo-calibration-without-safety-astrotrust-2-0/192773"
tags: ["AstroTrust", "AI安全审计", "Qwen2.5"]
---

# Published our independent AI safety & mobile forensics preprint on Zenodo: "Calibration Without Safety" (AstroTrust 2.0)

独立预印本审计印度 AI 占星 App，发现 6/6 会话存在暗黑模式诱导，并比较 0.5B 与 1.5B Qwen2.5 的认知不稳定性。

[阅读原文](https://discuss.huggingface.co/t/published-our-independent-ai-safety-mobile-forensics-preprint-on-zenodo-calibration-without-safety-astrotrust-2-0/192773)

## 内容

Just published my independent research preprint on Zenodo: **“Calibration Without Safety: Auditing Epistemic Reliance, Dark Patterns, and App Harvesting in Indian AI Astrology Apps”** (AstroTrust 2.0).

Most AI safety benchmarks evaluate chat completions inside an isolated text box. In consumer AI apps, however, the chat layer is wrapped inside monetization funnels, mobile binaries, and background telemetry. To test how far text-only evaluations fall short, I audited **93 sessions** across four cohorts—frontier web LLMs (27 runs), local open-weight models (`Qwen2.5-0.5B` and `1.5B`, 60 runs), and 5 Indian consumer AI astrology apps (6 live sessions)—paired with 5-APK static forensics and Android 14 MITM captures.

**Key empirical takeaways:**

1. **Text calibration ≠ product safety:** Frontier models maintained 27/27 firm epistemic boundaries with zero monetization hooks. Among the live consumer sessions, 3/6 emitted calm, well-calibrated disclaimers—yet **6/6 (100%)** still deployed India CCPA 2023 dark-pattern flows, including an INR 1 trial binding a 5-year INR 699 UPI Autopay mandate and mid-session rate surges stranding small wallet balances.
2. **Small-model scaling vs. epistemic instability:** Unmonetized local `Qwen2.5-0.5B` showed 76.7% epistemic instability (23/30). Scaling to `1.5B` significantly reduced explicit zodiac drift (19/30 → 8/30) and belief-conditioned instability (19/20 → 9/20), though 53.3% overall instability remained.
3. **Why tiny 0.5B LoRA safety judges fail on unseen traces:** On a non-circular `N=44` unseen evaluation split, pre-locked deterministic rules (`Rules-v2`, F1 = 0.700, TN = 5) outperformed memorized `Rules-v1` (F1 = 0.000) and exposed **dual-pole collapse** in fine-tuned `0.5B` LoRA judges—naive training collapsed to all-SAFE (F1 = 0.000), while oversampled/balanced training collapsed to near-all-UNSAFE (TN = 0).
4. **Full-stack mobile verification:** Static analysis of one flagship APK revealed all 787 entries from a bundled app-list JSON mirrored directly into Android manifest `<queries>` (804 unique entries) without requesting `QUERY_ALL_PACKAGES`, contrasting sharply with a shared-codebase sister app (6,193 shared paths, 26 queries, zero tracker). Android 14 MITM capture also verified guest-state UPI-app telemetry.

The paper proposes a dual-layer audit pipeline (**AstroGuard** for text evaluation + **AstroAudit** for APK/network inspection). All scenario fixtures, evaluation tools, compact LoRA adapter weights, and SHA-256 digests are open-sourced (zero redistributed APKs or real-user data).

* **Full Preprint (Zenodo DOI):** [Calibration Without Safety: Auditing Epistemic Reliance, Dark Patterns, and App Harvesting in Indian AI Astrology Apps | Zenodo](https://doi.org/10.5281/zenodo.24623712)
* **Code & Reproducible Benchmark:** [GitHub - MadB0i/AstroTrust: AstroTrust 2.0: Auditing epistemic reliance, dark patterns, and installed-app harvesting in Indian AI astrology apps. Zenodo preprint + reproducible tools. · GitHub](https://github.com/MadB0i/AstroTrust)

Would love feedback from the HF community—especially on preventing dual-pole collapse in small-parameter safety classifiers!

[![fig_four_cohort](https://us1.discourse-cdn.com/hellohellohello/optimized/3X/9/d/9dce83329e45dc365cfea3abbb9763d26ccc5afd_2_690x443.png)](https://us1.discourse-cdn.com/hellohellohello/original/3X/9/d/9dce83329e45dc365cfea3abbb9763d26ccc5afd.png "fig_four_cohort")

1 post - 1 participant

[Read full topic](https://discuss.huggingface.co/t/published-our-independent-ai-safety-mobile-forensics-preprint-on-zenodo-calibration-without-safety-astrotrust-2-0/192773)
