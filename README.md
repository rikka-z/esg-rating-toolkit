# ESG Rating Toolkit

> Smart questionnaire-filling agent for **MSCI / Sustainalytics / Wind / 华证** ESG ratings.
> Indicator-level semantic matching + gap analysis + auto-drafted argue emails.

---

## The Problem

After the April 30 ESG report deadline, listed companies enter the **rating engagement window** (typically May - August). Two parallel tracks:

### Track A · Active Ratings (机构主动抓取)
Rating agencies (MSCI, Sustainalytics, S&P CSA, etc.) auto-scrape public sources — annual reports, ESG reports, official websites, news releases. Companies have a **5-8 month update window** to:
- Submit corrections via the agency's portal
- Email the rating analyst with supplementary disclosure
- Argue against unreasonable indicator scores

### Track B · Passive Ratings (问卷填报)
Frameworks like CSA, CDP, Hang Seng require **200-500 question questionnaires** to be filled per company. Standard process:
1. Internal first-draft based on existing materials
2. Cross-functional meeting to fill gaps
3. Final submission

**Single client questionnaire cycle: 3-4 weeks. The bottleneck is indicator-level material discovery — finding the exact paragraph in the annual report that answers Question Q.4.2.7 about "board-level oversight of climate risk".**

---

## The Agent

Three modules, each addressing a specific bottleneck:

### Module 1 · Framework Indicator Library

A structured corpus of major rating frameworks, broken down to the indicator level:

```yaml
framework: MSCI ESG
pillar: Environmental
theme: Climate Change
indicator: Carbon Emissions Intensity
data_required:
  - Scope 1 emissions (tCO2e)
  - Scope 2 emissions (tCO2e)
  - Revenue (USD)
disclosure_format: tabular, time-series ≥3 years
weight_estimate: 4.2 / 100  (industry-adjusted)
typical_evidence_locations:
  - ESG Report > Climate Change section
  - Annual Report > Operating Statistics
```

Coverage at launch: MSCI, Sustainalytics, CSA, CDP, Wind, 华证.

### Module 2 · Semantic Matching Engine

**Input**: Company public materials (annual report, ESG report, official website, news releases) + target framework indicators.

**Logic**:
- Long-context Claude Opus 4.7 reads all source materials
- For each indicator, retrieve the top-3 most relevant passages
- Synthesize a draft answer with source citation
- Flag indicators with no matching evidence as **gaps**

**Output**:
- Draft answers for all matched indicators
- Gap list ranked by indicator weight
- Source citation map (which passage answers which indicator)

### Module 3 · Argue Email Composer

**Input**: Pre-rating result + company's actual disclosure + framework methodology.

**Logic**:
- Identify indicators where the company score < public disclosure suggests
- Locate the disclosure passage the rating analyst missed
- Draft a polite, evidence-cited rebuttal email

**Output**: Argue email drafts for analyst communication.

---

## Tech Architecture

```
┌──────────────────────────────────────────────────────────┐
│                Claude Code Harness                        │
├──────────────────────────────────────────────────────────┤
│  Knowledge Base                                           │
│  ├─ framework_library/                                    │
│  │   ├─ MSCI_ESG_indicators.yaml      (~280 items)       │
│  │   ├─ Sustainalytics_CSA.yaml       (~310 items)       │
│  │   ├─ CDP_Climate.yaml              (~150 items)       │
│  │   ├─ Wind_ESG.yaml                 (~200 items)       │
│  │   └─ 华证_ESG.yaml                  (~180 items)       │
│  └─ company_materials_loader/          (PDF/HTML parser) │
├──────────────────────────────────────────────────────────┤
│  Pipeline                                                 │
│  Materials → Chunking → Embedding → Indicator-level RAG  │
│           → Opus 4.7 synthesis → Draft + Gaps + Citations│
└──────────────────────────────────────────────────────────┘
```

**Why long context matters**: Annual reports are 200-400 pages. Splitting them into chunks loses cross-section linkages (e.g., a climate metric in the Operations section that answers a Governance indicator). Opus 4.7's long context handles full reports without manual chunking.

---

## Status

- ✅ MSCI / Sustainalytics indicator libraries — Constructed and validated against public methodology docs.
- ✅ Module 2 (Matching Engine) — Internal pilot use; precision/recall on benchmark indicators in iteration.
- 🟡 Module 3 (Argue Email) — Methodology designed, MVP pending.
- 🟡 CDP / Wind / 华证 libraries — Construction in progress.

---

## With 100T Tokens

1. **Framework library to 10+**: MSCI, Sustainalytics, CDP, Wind, 华证, 商道融绿, Hang Seng, ISS, FTSE Russell, Bloomberg ESG.
2. **Historical rating corpus**: Build a database of public rating results to reverse-engineer indicator weight implied by score deltas.
3. **Multi-client deployment**: Run the full pipeline for 8-10 listed company clients across the 2026 rating window.
4. **MiMo benchmark**: Compare MiMo vs Claude on Chinese-language semantic matching for 华证 / Wind frameworks.

---

## Disclaimer

All client identifiers are anonymized. Rating framework descriptions are based on publicly available methodology documents from MSCI, Sustainalytics, CDP, etc.
