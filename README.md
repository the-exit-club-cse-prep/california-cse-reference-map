# California Supplemental Examination (CSE) reference map

An open reference index for the 2026 California Supplemental Examination (CSE), the California Architects Board (CAB) exam every architect needs for a California license. Not to be confused with computer science and engineering: this CSE is for California architects.

It collects in one place what is otherwise spread across CAB's site, the PSI handbook, Board meeting PDFs and the California codes: the 58 Knowledge Statements with their public legal references (in Markdown and JSON), CAB's pass-rate tables as clean CSV, and a tracker of the 2025 to 2027 rule changes.

Maintained by [The Exit Club](https://theexit.club/), an independent California CSE study guide written by California architects. Last checked December 10, 2026.

## Contents

- [What's in this repository](#whats-in-this-repository)
- [The exam at a glance](#the-exam-at-a-glance)
- [The five content areas](#the-five-content-areas)
- [Official sources](#official-sources)
- [Free study notes, cheat sheet and video walkthroughs](#free-study-notes-cheat-sheet-and-video-walkthroughs)
- [Channels](#channels)
- [Corrections and contributions](#corrections-and-contributions)
- [Independence](#independence)
- [License](#license)

## What's in this repository

| File | What it is |
|---|---|
| [`k1-k58-official-references.md`](k1-k58-official-references.md) | All 58 Knowledge Statements (K1 to K58), grouped by content area, each with its public statutes, regulations, Title 24 code chapters and agency pages |
| [`k1-k58-official-references.json`](k1-k58-official-references.json) | Machine-readable JSON version of all 58 Knowledge Statements, five content areas and 327 official reference links |
| [`data/cab-cse-pass-rates-2018-2026.csv`](data/cab-cse-pass-rates-2018-2026.csv) | CAB's annual CSE pass rates for fiscal years 2018/19 to 2022/23, 2024/25 (aggregated from all four quarterly packets) and 2025/26 by candidate category |
| [`data/cab-cse-pass-rates-quarterly-2024-2026.csv`](data/cab-cse-pass-rates-quarterly-2024-2026.csv) | CAB's quarterly CSE pass rates, January 2024 to September 2026, with the Board packet PDF for each |
| [`data/SOURCES.md`](data/SOURCES.md) | Column definitions, every source PDF, and the known gaps in CAB's data |
| [`oct-2025-concurrent-testing-rule.md`](oct-2025-concurrent-testing-rule.md) | The October 1, 2025 rule that lets candidates take the CSE before the ARE, the two CAB pages that still say otherwise, and the 2026 and 2027 changes |
| [`CITATION.cff`](CITATION.cff) | Standard Citation File Format metadata for citing this reference map and dataset |

## The exam at a glance

| | |
|---|---|
| Run by | California Architects Board, delivered by PSI |
| Format | 100 scored multiple-choice questions plus unscored trial questions, about 3.5 hours |
| Where | PSI test centers: 20 listed in California and 22 in other states (April 2026 handbook) |
| Fee | $100 an attempt |
| After a fail | Wait 90 days, apply again, retake the whole exam |
| Pass rate | 71% of 1,178 examinees in fiscal year 2025/26 (CAB, November 12, 2026 Board materials) |
| Since October 1, 2025 | Can be taken before finishing the ARE, AXP or eight years of experience |
| Who must pass it | Everyone licensed as an architect in California, including architects licensed in other states. CAB: "There is no waiver of this requirement." |

## The five content areas

From the CSE Handbook, April 2026 edition. The handbook calls the weights approximate.

| # | Content area | Weight | Knowledge Statements | Count |
|---|---|---|---|---|
| 1 | Contract Development / Project Planning | 25% | K1 to K14 | 14 |
| 2 | Schematic Design / Discretionary Approvals | 30% | K15 to K32 | 18 |
| 3 | Design Development | 15% | K33 to K37 | 5 |
| 4 | Construction Documents / Permitting | 10% | K38 to K43 | 6 |
| 5 | Project Bidding and Construction | 20% | K44 to K58 | 15 |
| | **Total** | **100%** | | **58** |

The test plan comes from CAB's 2020 occupational analysis. A new analysis was scheduled to finish by June 30, 2026. No new test plan had been published as of December 10, 2026.

## Official sources

**California Architects Board**

- CSE Handbook, PSI for CAB, April 2026: https://test-takers.psiexams.com/api/content/bulletin/2519
- CSE Reference Material (CAB's reference list): https://www.cab.ca.gov/cand/cse/ref_mat.shtml
- CSE Test Plan: https://www.cab.ca.gov/cand/cse/test_plan.shtml
- Preparing for the Examination: https://www.cab.ca.gov/cand/cse/prepare_cse.shtml
- CSE Results: https://www.cab.ca.gov/cand/cse/results.shtml
- Starting the Licensure Process: https://www.cab.ca.gov/cand/become_arch/lic_process.shtml
- ARE and CSE testing eligibility: https://www.cab.ca.gov/cand/are/eligib.shtml
- Fees: https://www.cab.ca.gov/cand/become_arch/fees.shtml
- Reciprocity: https://www.cab.ca.gov/cand/recip/index.shtml
- Architects Practice Act with regulations, April 1, 2026: https://www.cab.ca.gov/docs/publications/architects-practice-act.pdf

**PSI**

- Book the CSE: https://test-takers.psiexams.com/caarb

**NCARB**

- Fees: https://www.ncarb.org/fees
- ARE 5.0 pass rates: https://www.ncarb.org/pass-the-are/pass-rates

**Plain-language fact pages** (each cites its CAB, PSI or NCARB source): https://theexit.club/exam-facts/

- Pass rate: https://theexit.club/exam-facts/pass-rate/ ([video walkthrough](https://www.youtube.com/watch?v=9KgQGQ3Puto))
- CSE before the ARE: https://theexit.club/exam-facts/before-the-are/ ([video walkthrough](https://www.youtube.com/watch?v=oHsQQyEamH4))
- Cost and sign-up steps: https://theexit.club/exam-facts/cost/ and https://theexit.club/exam-facts/sign-up/ ([video walkthrough](https://www.youtube.com/watch?v=-9RpwewSQDE))
- CSE steps and fees calculator: https://theexit.club/exam-facts/calculator/
- CSE vs. ARE: https://theexit.club/exam-facts/cse-vs-are/ ([video walkthrough](https://www.youtube.com/watch?v=IZVrV-0zcvY))
- Out-of-state architects and reciprocity: https://theexit.club/exam-facts/out-of-state/ ([video walkthrough](https://www.youtube.com/watch?v=sB95mpJPB_U))
- Exam day at PSI: https://theexit.club/exam-facts/exam-day/ ([video walkthrough](https://www.youtube.com/watch?v=lDnboDHNbzE))
- How long to study (4-week plan): https://theexit.club/exam-facts/study-time/ ([video walkthrough](https://www.youtube.com/watch?v=aNMIo_AbdNI))
- If you fail and 90-day retake rules: https://theexit.club/exam-facts/if-you-fail/ ([video walkthrough](https://www.youtube.com/watch?v=lUVmy_MXAlY))
- After passing (license and stamp rules): https://theexit.club/exam-facts/after-passing/ ([video walkthrough](https://www.youtube.com/watch?v=PWO_PDXBTn4))
- What changed in 2025 and 2026: https://theexit.club/exam-facts/changes/
- Compare CSE study options: https://theexit.club/compare/

## Free study notes, cheat sheet and video walkthroughs

Thirteen of the 58 Knowledge Statements have a free written study note, audio recording, flashcards, practice quiz and YouTube video walkthrough, with no account needed, at https://theexit.club/study-notes/. A printable 6-page [2026 California CSE Master Cheat Sheet (PDF)](https://theexit.club/2026-california-cse-master-cheat-sheet.pdf) and a free 35-question [PSI-style practice exam simulator](https://theexit.club/exam-simulator/) are open too.

| Content area | Free study notes and video walkthroughs |
|---|---|
| 1. Contract Development / Project Planning | [K1 Architects Practice Act](https://theexit.club/study-notes/k1/) ([video](https://www.youtube.com/watch?v=T2ulxXpJf30)), [K2 Project scope and schedule](https://theexit.club/study-notes/k2/) ([video](https://www.youtube.com/watch?v=fVwqICSlUmk)), [K5 Contract types](https://theexit.club/study-notes/k5/) ([video](https://www.youtube.com/watch?v=_7SSQHeNy2s)), [K10 Project team responsibilities](https://theexit.club/study-notes/k10/) ([video](https://www.youtube.com/watch?v=OujXMO17DKQ)) |
| 2. Schematic Design / Discretionary Approvals | [K21 CEQA](https://theexit.club/study-notes/k21/) ([video](https://www.youtube.com/watch?v=REZqvdWPHsU)), [K22 California Coastal Act](https://theexit.club/study-notes/k22/) ([video](https://www.youtube.com/watch?v=9N8ZUAjNKTA)), [K25 California Building Standards Code](https://theexit.club/study-notes/k25/) ([video](https://www.youtube.com/watch?v=cyS83BmgnKM)), [K28 CALGreen](https://theexit.club/study-notes/k28/) ([video](https://www.youtube.com/watch?v=x8QJp5ZVZ1w)) |
| 3. Design Development | [K33 Integrating building systems](https://theexit.club/study-notes/k33/) ([video](https://www.youtube.com/watch?v=cWiU_0_NgiM)), [K35 Site hazards](https://theexit.club/study-notes/k35/) ([video](https://www.youtube.com/watch?v=OgEW5tPrk3I)) |
| 4. Construction Documents / Permitting | [K41 Working with regulatory agencies](https://theexit.club/study-notes/k41/) ([video](https://www.youtube.com/watch?v=Fm90lbw0Qb4)) |
| 5. Project Bidding and Construction | [K46 Liens and payment protection](https://theexit.club/study-notes/k46/) ([video](https://www.youtube.com/watch?v=Mrf4k8Vytbw)), [K56 Observation, submittals and RFIs](https://theexit.club/study-notes/k56/) ([video](https://www.youtube.com/watch?v=hJQMM2XSyqY)) |

## Channels

- Website and free study tools: https://theexit.club/
- YouTube video lessons and exam facts: https://www.youtube.com/@TheExitClub-CSE-Prep
- LinkedIn: https://www.linkedin.com/company/the-exit-club-cse/
- Reddit CSE study notes: https://www.reddit.com/user/TheExitClub-CSE-Prep/

## Corrections and contributions

CAB updates its pages and regulations without much notice, so corrections are welcome.

1. **Open an issue** with the file and line, what's wrong, and a link to the official source (CAB, PSI, NCARB, leginfo.legislature.ca.gov, a state agency or the code publisher). For a pass-rate figure, give the Board packet PDF and page number.
2. **Or open a pull request.** Keep it to public citations and official data. Please do not add study note text, practice questions or anything copied from paid materials.
3. Plain text style: no em dashes or semicolons in prose, so the files stay easy to diff and quote.

Questions that need a ruling on your own eligibility belong with CAB (cab@dca.ca.gov), not here.

## Independence

This is an independent reference. It is not published, endorsed or reviewed by the California Architects Board, the Department of Consumer Affairs, PSI or NCARB. Knowledge Statement wording is quoted from the CSE Handbook. Statutes, regulations and codes are linked at their official or publisher sources and are the controlling text. Nothing here is legal advice, and nothing here predicts or guarantees an exam result. If anything here differs from CAB, CAB is right.

## License

Creative Commons Attribution 4.0 International (CC BY 4.0). See [LICENSE](LICENSE). Credit "The Exit Club, California CSE reference map" with a link to this repository. Official documents, statutes, regulations and codes linked from here belong to their publishers and keep their own terms.
