# Sources for the pass-rate data

Every number in the two CSV files was read in a public California Architects Board (CAB) document. CAB doesn't keep a pass-rate page for the California Supplemental Examination (CSE). It prints the figures in the materials for its Board meetings and in its Sunset Review Report, so they are collected here in one place.

Checked December 2, 2026. Every URL below returned HTTP 200 on that date.

## Files

| File | Rows | What it holds |
|---|---|---|
| `cab-cse-pass-rates-2018-2026.csv` | 10 | Fiscal years 2018/19 to 2022/23 for all candidates, and fiscal year 2025/26 by candidate category |
| `cab-cse-pass-rates-quarterly-2024-2026.csv` | 11 | Each calendar quarter from January 2024 to September 2026: examinees, the overall pass rate and the in-state first-time pass rate |

## Columns

`cab-cse-pass-rates-2018-2026.csv`

| Column | Meaning |
|---|---|
| `fiscal_year` | California state fiscal year, July 1 to June 30 |
| `period_start`, `period_end` | ISO dates for that fiscal year |
| `candidate_category` | `All candidates`, or one of CAB's four categories for 2025/26 |
| `examinees` | People who sat the CSE in that period |
| `pass_rate_pct` | Percent who passed, as printed by CAB (whole number) |
| `source_title`, `source_url` | The CAB document the row was read from |

`cab-cse-pass-rates-quarterly-2024-2026.csv`

| Column | Meaning |
|---|---|
| `calendar_quarter` | `YYYY-Qn` |
| `period_start`, `period_end` | ISO dates for the quarter |
| `fiscal_year` | The state fiscal year the quarter falls in |
| `examinees_all` | People who sat the CSE that quarter |
| `pass_rate_all_pct` | Percent of all examinees who passed |
| `pass_rate_in_state_first_time_pct` | Percent of in-state, first-time examinees who passed |
| `board_meeting_date` | Date of the Board meeting whose materials report the quarter (first day, for the December 5 and 6, 2024 meeting) |
| `source_url` | The meeting materials PDF |

Candidate categories: **in-state** candidates are getting their first architect license in California. **Reciprocity** candidates already hold a license in another U.S. jurisdiction or an NCARB Certificate. **First time** and **repeat** refer to CSE attempts.

## Documents

| Period reported | Document | URL |
|---|---|---|
| Fiscal years 2018/19 to 2022/23 | 2023 Sunset Review Report | https://www.cab.ca.gov/docs/publications/cab_sunset_report_2023.pdf |
| January to March 2024 | Board meeting materials, June 6, 2024 | https://www.cab.ca.gov/docs/meetings/2023-24/20240606_packet.pdf |
| April to June 2024 | Board meeting materials, September 13, 2024 | https://www.cab.ca.gov/docs/meetings/2024-25/20240913_materials.pdf |
| July to September 2024 | Board meeting materials, December 5 and 6, 2024 | https://www.cab.ca.gov/docs/meetings/2024-25/20241205_06_packet.pdf |
| October to December 2024 | Board meeting materials, February 20, 2025 | https://www.cab.ca.gov/docs/meetings/2024-25/20250220_materials.pdf |
| January to March 2025 | Board meeting materials, June 5, 2025 | https://www.cab.ca.gov/docs/meetings/2024-25/20250605_materials.pdf |
| April to June 2025 | Board meeting materials, August 21, 2025 | https://www.cab.ca.gov/docs/meetings/2025-26/20250821_materials.pdf |
| July to September 2025 | Board meeting materials, November 6, 2025 | https://www.cab.ca.gov/docs/meetings/2025-26/20251106_materials.pdf |
| October to December 2025 | Board meeting materials, February 26, 2026 | https://www.cab.ca.gov/docs/meetings/2025-26/20260226_materials.pdf |
| January to March 2026 | Board meeting materials, May 21, 2026 | https://www.cab.ca.gov/docs/meetings/2025-26/20260521_materials.pdf |
| April to June 2026 | Board meeting materials, September 10, 2026 | https://www.cab.ca.gov/docs/meetings/2025-26/20260910_materials.pdf |
| July to September 2026, and fiscal year 2025/26 by category | Board meeting materials, November 12, 2026 | https://www.cab.ca.gov/docs/meetings/2025-26/20261112_materials.pdf |

The folder names in CAB's URLs (`2023-24`, `2024-25`, `2025-26`) are CAB's own and don't always match the quarter reported. They are copied exactly.

## Known gaps and quirks

1. **No annual rows for fiscal years 2023/24 and 2024/25.** We haven't found an annual CAB table for those two years. Their quarters are in the quarterly file. We didn't add quarters together to make annual rows, because CAB's own quarterly and annual tables don't always match (next point).
2. **1,176 against 1,178.** CAB's four quarterly tables for fiscal year 2025/26 add up to 1,176 examinees. Its table for the whole year says 1,178. Both are recorded as printed.
3. **Rounding.** CAB prints whole-number percentages. Multiplying a rate by its examinee count won't always give a whole number of people.
4. **No reasons given.** CAB doesn't explain the swings between quarters, for example 58% in July to September 2025 against 86% in April to June 2026.
5. **Two rates per quarter.** The quarterly file records the overall rate and the in-state first-time rate for each quarter. The four-category breakdown is recorded only for fiscal year 2025/26.

Found a mistake, or a newer Board packet? Open an issue with the PDF link and page number.
