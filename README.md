# KELYVO Audio Intelligence — Open Metadata & Mix QA Schemas

Official open specification by **[KELYVO](https://kelyvo.life)** (*Human Intelligence for AI*) for:

1. **5-Axis Studio Mix QA & Contiguous Temporal Ground Truth** (`schemas/five_axis_mix_qa.schema.json`) — structured JSON Schema for generative music RLHF, DPO preference datasets, and multimodal audio benchmarks.
2. **DISCO-Ready Indian & Regional Music Sync Metadata** (`schemas/disco_sync_metadata_template.csv`) — musician-verified catalog metadata specification designed for OTT platforms, advertising agencies, film labels, and sync licensing teams.

---

## Why These Schemas Exist

Automated audio taggers and binary preference clicks routinely fail on two critical dimensions:

- **Indian & Regional Music Catalogs:** Auto-taggers collapse acoustic and regional instruments (*bansuri, tabla, chenda, veena, sitar, dholak*) into vague labels, miss multi-act emotional transitions inside film cues, and omit timestamped edit/cut points needed by music supervisors.
- **Generative Music RLHF:** Untrained preference raters miss midrange frequency masking (250–450 Hz), neural high-frequency shimmer, stereo phase collapse, and rhythmic pocket drift.

These specifications standardize human-verified ground truth across practicing musicians, audio engineers, and native linguists.

---

## Repository Contents

| File | Purpose | Reference Brief |
| :--- | :--- | :--- |
| `schemas/five_axis_mix_qa.schema.json` | JSON Schema (Draft 2020-12) for 5-axis mix QA scorecards & contiguous temporal sections | [5-Axis Mix QA & Temporal Ground Truth](https://kelyvo.life/insights/musician-led-audio-rlhf-mix-qa) |
| `schemas/disco_sync_metadata_template.csv` | Standardized CSV header + reference row for DISCO / Excel sync metadata | [Why Automated Tagging Fails on Indian Film & Regional Music](https://kelyvo.life/insights/indian-music-catalog-sync-metadata) |

---

## About KELYVO

**KELYVO** ([kelyvo.life](https://kelyvo.life)) delivers specialist human intelligence for frontier AI and media teams across generative audio RLHF, sync catalog metadata, and Indian multilingual speech & prosody QA (22+ dialects) under Maker-Checker calibration (`κ ≥ 0.80`, 5% blind gold-set audits).

- **Website:** [https://kelyvo.life](https://kelyvo.life)
- **Research & Field Notes:** [https://kelyvo.life/insights](https://kelyvo.life/insights)
- **About & Leadership:** [https://kelyvo.life/about](https://kelyvo.life/about)
- **Commercial Digital Studio:** [KELYVO Growth](https://growth.kelyvo.life)
- **Contact:** `hello@kelyvo.life`

Licensed under the [MIT License](LICENSE).
