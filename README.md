# Systematic Governance Literature Review — Coded Dataset (PhD Thesis Supplementary Data)

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.25755224.svg)](https://doi.org/10.5281/zenodo.25755224)

Supplementary datasets accompanying **Chapter 2 (Sections 2.4 and 2.5)** and **Annexes 9b–9d** of the doctoral thesis by **Martin Schmalzried** (University College Dublin).

- **Permanent Zenodo DOI:** https://doi.org/10.5281/zenodo.25755224
- **Archived Release:** https://github.com/Marmamusic/phd-thesis-metaverse-governance-data/releases/tag/v1.2

## Files in this Repository

| File | Description |
| --- | --- |
| `Literature_review_Governance_metaverse.xlsx` | Complete recoded coding workbook (`Sheet1`, 100 contiguous rows spanning `A1:L100`, Columns A–L), live formula summary (`Summary_Counts`), and DOI/citation metadata (`Metadata`). Cleaned, deduplicated, and coded with a controlled `snake_case` taxonomy (0 blanks, 0 duplicates). |
| `Literature_Review_Coding_Summary_Annex9b.xlsx` | Compact summary workbook prepared for Annex 9b: dataset counts (`Overview`), exact code frequencies with percentages for `n = 88` metaverse papers and `n = 10` Handbook chapters (`Code_Frequencies`), and 5 illustrative sample entries (`Sample_Rows`). |
| `Literature_review_Simondon_RECODED.xlsx` | Recoded Simondon, individuation, and metaverse literature review workbook (Section 2.5 & Annex 9d; `Sheet1` spanning `A1:I57` with **56 unique publications** reconciled from 61 PDFs across 5 folders: 5 duplicate file copies removed, 1 paywall preview flagged — `Nandwani, 2024`), Q1–Q6 controlled `snake_case` coding + analytical group (`G1–G5`: `22 / 6 / 12 / 11 / 5`), and collision-safe live formula summary (`Summary_Counts`). |

## Dataset Composition (`Sheet1`)

- **Total rows:** 100 contiguous rows (`A1:L100`, 0 blank rows, 0 empty cells, 0 duplicates)
- **Header & section-divider rows:** 2 (Row 1 headers; Row 90 *Media Governance Handbook* divider)
- **Metaverse governance papers (rows 2–89):** 88 unique papers (all 12 columns populated)
- **Contextual chapters (rows 91–100):** 10 chapters from the *Handbook of Media and Communication Governance*
- **Total unique coded entries:** 98

*Note: The September 2026 special issue of* Internet Policy Review *("Governing the metaverse through the lens of the public sphere", Vol. 15, Issue 3), discussed at the end of Section 2.4, is cited separately in the thesis text and is not included in `Sheet1`.*

## Coding Schema (Columns A–L)

| Col. | Header | Mode (`n = 88`) | Mapped Review Question & Description |
| --- | --- | --- | --- |
| A | `File name` | — | Source PDF filename (39 rows retain a legacy `DONE ` prefix; all 98 entries are fully coded). |
| B | `Full title` | — | Bibliographic title of the paper or chapter. |
| C | `Governance target` | Multi-label (11 codes) | **Q1** — Object of governance: what is being governed (semicolon-separated controlled tags). |
| D | `Level of governance` | Multi-label (7 codes) | **Q2** — Layer of governance: regulation, platform policy/ToS, moderation, protocol, standards, DAO/community, or multi-layer. |
| E | `Unit of analysis` | Single-label (5 codes) | **Q3** — Primary unit: metaverse ecosystem, specific platform/world, protocols/DAOs, broader digital/tech, or user communities. |
| F | `Governance of/over` | Single-label (4 + 1 codes) | **Q2 (direction)** — `of`, `over`, `both`, `by` (plus `other_non_metaverse` for the 10 Handbook chapters). |
| G | `Normative anchor` | Multi-label (9 codes) | **Q4** — Normative framework defining "good governance". |
| H | `Primary value` | Single-label (13 codes) | **Q4 (values)** — Core value prioritised. |
| I | `Epistemic commitment` | Single-label (8 codes) | **Q5** — Research mode. |
| J | `Problems` | Multi-label (12 codes) | **Q6** — Main governance problems and risks identified. |
| K | `Solutions` | Multi-label (12 codes) | **Q6** — Proposed regulatory, institutional, technical, or community solutions. |
| L | `Philosophical aspects` | Single-label (3 codes) | **Q7** — Orientation: `hybrid`, `process_centric`, or `outcome_centric`. |

## Simondon Literature Review Dataset (`Literature_review_Simondon_RECODED.xlsx`)

- **Scope (Section 2.5 & Annex 9d):** 61 PDF files across 5 source folders → **56 unique publications** (55 full-text + 1 abstract-only preview, `Nandwani, 2024`; 5 duplicate copies reconciled separately).
- **Columns (`A1:I57`):** `File name` (`A`), `Full title` (`B`), Q1 depth of engagement with Simondon (`C`), Q2 Simondonian concepts mobilised (`D`, multi-tag), Q3 secondary thinkers (`E`, multi-tag), Q4 epistemic / operationalisation (`F`), Q5 co-individuation via governance (`G`), Q6 normative approach (`H`, multi-tag), and analytical group (`I`: `g1_simondon_media=22`, `g2_vr_phenomenology=6`, `g3_governance_minimal_simondon=12`, `g4_bridging_simondon_vr_or_gov=11`, `g5_incidental=5`).
- **Live summary (`Summary_Counts`):** Delimited-token `COUNTIF` formulas (preventing substring collisions such as `individuation` inside `transindividuation`), `100.0%` checks on single-tag columns, and average tags/paper on multi-tag totals.

## Suggested Citation (APA 7)

> Schmalzried, M. (2026). *Systematic governance literature review — Coded dataset* (Version v1.2) [Data set]. Zenodo. https://doi.org/10.5281/zenodo.25755224 *(concept/prior version DOI; check Zenodo for the newly minted v1.2 version DOI if citing v1.2 specifically)*

## Licence

Data and documentation made available under [Creative Commons Attribution 4.0 International (CC BY 4.0)](https://creativecommons.org/licenses/by/4.0/).
