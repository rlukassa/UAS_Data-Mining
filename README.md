# Mining DBLP Research Patterns for Business Development

**A Transactional Data Mining Approach to Revenue Opportunity Discovery** *(IF4041 Data Mining — UAS Project 2)*

## Authors
- **Lukas Raja Agripa** — School of Electrical Engineering and Informatics, Institut Teknologi Bandung (`lukasagripa27@gmail.com`)
- **Zahran Nizar Fadhlan** — Faculty of Mechanical and Aerospace Engineering, Institut Teknologi Bandung (`zahrannizarfadhlan@gmail.com`)

---

## Project Overview

This project investigates how large-scale bibliographic records from **DBLP** can be transformed into structured analytical evidence to support B2B business development and revenue opportunity discovery. Using an incremental XML streaming parser, **373,436** `article` and `inproceedings` records (2015–2025) across curated conferences and journals in **10 research domains** were extracted, enriched with a **34-category title lexicon**, and modeled into four distinct transactional databases (`T1`–`T4`).

Frequent pattern mining (**FP-Growth**, **Apriori** benchmarking, closed/maximal itemsets, association rules, and **2017–2019 vs. 2023–2025 emerging-pattern analysis**) was then translated into two concrete business alternatives evaluated via a **20,000-run Monte Carlo simulation** and a **weighted decision matrix** over a proposed **90-day validation pilot**.

---

## Repository Structure

```text
UAS_Data-Mining/
├── docs/
│   └── Lukas Raja Agripa_Zahran Nizar Fadhlan_UAS Project 2.pdf   # IEEE-format project report
├── notebook/
│   └── DBLP_Data_Mining_Business_Development (1).ipynb            # End-to-end analysis & simulation notebook
├── presentation/
│   ├── Lukas Raja Agripa_Zahran Nizar Fadhlan_UAS Project 2.pdf   # Presentation deck (PDF)
│   └── Lukas Raja Agripa_Zahran Nizar Fadhlan_UAS Project 2.pptx  # Presentation deck (PowerPoint)
├── README.md                                                      # Project documentation
└── README.txt                                                     # Original placeholder file
```

---

## Methodology

### 1. Data Sources & Scope
- **DBLP XML Dump**: Stream-parsed `article` and `inproceedings` records from 2015–2025 inclusive, deduplicated by DBLP key and filtered to curated venues across 10 domains (**373,436** records). Largest domains:
  - *AI and Machine Learning*: 90,640 records
  - *Computer Vision and Multimedia*: 56,392 records
  - *Data Mining and Web*: 44,777 records
  - *NLP and Bahasa*: 39,083 records
- **External Context (World Bank API)**: Retrieves research-capacity indicators (`SP.POP.SCIE.RD.P6` researchers per million and `IP.JRN.ARTC.SC` journal articles; `GB.XPD.RSDV.GD.ZS` timed out in the recorded run) for Indonesia, Malaysia, Singapore, Thailand, and Vietnam (2015–2024).

### 2. Title-Based Topic Extraction & Transactional Design
A 34-category case-insensitive regular-expression lexicon is applied to publication titles (multi-label coverage: **55.8%** of papers receive ≥1 topic; **18.6%** receive ≥2 topics). Four transactional databases are constructed:

| ID | Transactions | Transaction Unit | Business Question |
| :--- | ---: | :--- | :--- |
| **T1** | 208,543 | One paper (topics + domain, era, team-size bucket, venue type) | Which topics co-occur, and how do they relate to publication context? |
| **T2** | 135,604 | One researcher-name string in one era (≥2 papers, ≥2 topics) | Which combinations of expertise appear in the same researcher-era profile? |
| **T3** | 202,666 | One researcher-name string in one era (≥2 papers, ≥2 venues) | Which venues and domains are connected by recurring author-name footprints? |
| **T4** | 473 | One venue in one year (topics rising ≥1.3× YoY with count ≥5) | Which topics are increasing together within the same venue-year? |

### 3. Pattern Mining & Evaluation
- **FP-Growth** (max itemset length = 3) with **Apriori** benchmarked on a 40,000-transaction `T1` sample.
- **Association Rules** filtered by support, confidence, lift, and leverage, plus **Closed / Maximal** itemset summarization.
- **Emerging Pattern Comparison** contrasting **2017–2019 (old era)** vs. **2023–2025 (new era)** using a composite score of normalized log growth, new-era support, and new-era lift.

---

## Key Analytical Findings

- **T1 (Topic Co-Occurrence & Emerging Bundles)**: 602 frequent itemsets and 301 association rules generated. Top topic rule: `LLM and Generative AI → NLP` (support `0.0333`, confidence `0.4062`, lift `3.7682`). Leading new-era bundles include `LLM and Generative AI + NLP` (6,830 papers), `Computer Vision + LLM and Generative AI` (1,648 papers), `Computer Vision + Multimodal + NLP` (1,267 papers, lift `2.99`), and `Federated Learning + Privacy` (377 papers, lift `5.04`).
- **T2 (Researcher-Era Skill Profiles)**: 74,622 qualifying profiles in 2023–2025 (up from 18,209 in 2017–2019). Top combinations: `LLM and Generative AI + NLP` (22,069), `Computer Vision + LLM and Generative AI` (16,466), and `Efficiency and Compression + LLM and Generative AI` (13,204).
- **T3 (Cross-Domain Venue Bridges)**: 876 cross-domain venue pairs with ≥30 new-era occurrences; **69.8%** of qualifying 2023–2025 multi-venue profiles span ≥2 domains. Top pair: `CVPR + NeurIPS` (10,273 profiles), followed by `EMNLP + NeurIPS` (7,419) and `ACL + NeurIPS` (7,124).
- **T4 (Rising Topics Together)**: Leading rules include `Cybersecurity + LLM → AI for Software Engineering` (lift `4.81`) and `Diffusion Models + Privacy → Federated Learning` (lift `4.41`).

---

## Business Alternatives & Decision Summary

Two B2B alternatives were formulated and evaluated over a 12-month horizon using a **20,000-run Monte Carlo simulation** and a **weighted decision matrix**:

| Metric / Criterion | Alternative A: Emerging-Tech Bundle Academy | Alternative B: Cross-Domain Talent & Partnership Intelligence |
| :--- | :--- | :--- |
| **Offering** | Corporate training & certification cohorts (`T1`, `T2`) | Research/talent intelligence subscription & sponsored events (`T3`) |
| **Average Revenue** | Rp 8.54 billion (P10–P90: Rp 3.90–14.29B) | Rp 5.72 billion (P10–P90: Rp 3.35–8.52B) |
| **Average Profit** | Rp 2.87 billion (P50: Rp 2.49B) | Rp 2.13 billion (P50: Rp 1.94B) |
| **Probability of Loss** | 1.21% | 2.15% |
| **Aggregate Profit Margin** | 33.65% | 37.17% |
| **Break-Even / Pilot Trigger** | ~1.7% / 2.1% conversion | ~2.8% / 3.4% conversion |
| **Weighted Decision Score** | **4.69 / 5.00** | **4.07 / 5.00** |

> **Provisional Recommendation**: Prioritize **Alternative A (Emerging-Tech Bundle Academy)** for an initial **90-day validation pilot** (analytics repair → customer discovery → minimum offer → paid cohort → go/no-go review), while keeping **Alternative B** as a smaller discovery experiment pending author entity resolution and institutional enrichment.

---

## Running the Notebook

1. **Environment**: Python 3.9+ with Jupyter Notebook / Google Colab.
2. **Dependencies** (auto-installed in Cell 2 of the notebook):
   ```bash
   pip install mlxtend lxml seaborn scipy numpy pandas requests matplotlib
   ```
3. **Execution**: Open and run `notebook/DBLP_Data_Mining_Business_Development (1).ipynb`. The notebook downloads the DBLP XML dump (`dblp.xml.gz` & `dblp.dtd`), runs the full pipeline, and exports charts/tables to an `outputs/` directory.

---

## Limitations & Notes
- Overlapping regex definitions (e.g., `LLM and Generative AI` vs. `NLP`) and title-only extraction can inflate co-occurrence.
- Emerging-pattern growth ratios use an imputed denominator ($\theta_o / 2$) when an itemset is absent from old-era frequent itemsets.
- `T3` relies on author-name strings rather than persistent author IDs, and financial assumptions in the Monte Carlo model require empirical validation during the 90-day pilot.
