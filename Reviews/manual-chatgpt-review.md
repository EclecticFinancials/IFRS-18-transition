# Independent review of the IFRS 18 transition manual (draft v2)

*Saved verbatim as received from the user, 16 December 2026. Reviewer: Gemini (used because the ChatGPT free limit was exhausted); the file keeps the name the user specified. The reviewer saw only the manual brief, the manual (draft v2) and the final paper, not Claude's grades.*

---

### 1. Missing Source Files Referenced by the Brief

* **Problem:** The brief requires the manual to agree with `Paper/ifrs18-briefing-paper.md`, `Brief/01-paper-brief.md`, and `Brief/saher-company-data.md`, and to report any conflicts. Only `ifrs18-briefing-paper.md` was attached alongside the manual draft and brief; `Brief/01-paper-brief.md` (the decisions log) and `Brief/saher-company-data.md` (the raw source figures) are missing from the attached files.


* **Evidence:** Section 2 of `02-manual-brief.md` lists `Paper/ifrs18-briefing-paper.md`, `Brief/01-paper-brief.md`, and `Brief/saher-company-data.md`. The manual draft cites "decision 17" (Section 4), "decision 14" (Section 2), "decision 18" (Section 6.3), and "decision 4" (Section 4 & 12), which cannot be independently verified against the decisions log because `Brief/01-paper-brief.md` is not attached.


* **Severity:** High
* **Suggested fix:** Provide `Brief/01-paper-brief.md` and `Brief/saher-company-data.md` so all decisions, source numbers, and potential conflicts can be audited in full.



### 2. Unchecked Word Count Against the 3,000–4,500 Word Limit (Excluding Tables)

* **Problem:** The brief specifies a length of 3,000–4,500 words excluding tables, and Pass-or-Fail Check 7 checks that the length is 3,000–4,500 words. A reliable non-table word count cannot be confirmed by inspection alone without running a script/word counter, and markdown formatting/headings/blockquotes can affect counts depending on how words are tallied.


* **Evidence:** Section 3 ("Length: 3,000-4,500 words, excluding tables") and Pass-or-Fail Check 7 in `02-manual-brief.md` require compliance with this word range. The draft in `ifrs18-transition-manual.md` contains extensive prose across 14 sections plus a checklist, glossary, points not verified, and reference list.


* **Severity:** High
* **Suggested fix:** Run a word count script on `ifrs18-transition-manual.md` that strips Markdown table rows/delimiters (and decide consistently whether headings, blockquotes, and reference entries are counted), trimming or expanding prose so non-table prose falls strictly within 3,000–4,500 words.



### 3. Internal Contradiction on Timing / Status ("Draft v2, after grading round 2" vs. Pre-FY2027/FY2028 Dates)

* **Problem:** The manual header says `Status: Draft v2, after grading round 2` dated `16 December 2026`, whereas the brief states `Run at most 2 rounds of grading` and asks to draft the manual, run checks, and give round 1 grades. Additionally, several timetable steps set "proposed" dates in January–August 2027 (e.g., T1–T2 in January 2027).


* **Evidence:** Header of `ifrs18-transition-manual.md` reads `Date: 16 December 2026` and `Status: Draft v2, after grading round 2`, conflicting with `02-manual-brief.md` Section 4 ("Run at most 2 rounds of grading") and the closing instruction ("Draft the manual, run the checks and give round 1 grades with evidence").


* **Severity:** Medium
* **Suggested fix:** Align the status line with the actual review/grading stage and clarify that the proposed schedule dates (e.g., January 2027 onward) are forward-looking target dates rather than already-completed milestones.

### 4. Unverified Citation / Content: `IAS 7.34A` and `IAS 7.33A` Paragraph Numbering Check

* **Problem:** The manual cites `IAS 7.18(b), 33A, 34A` and `IAS 7.31` for cash flow presentation and classification of interest and dividends under amended IAS 7. Because no external IFRS 7/IAS 7 full-text lookup tool was called and only the briefing paper is attached, the exact paragraph numbers `33A` and `34A` in the 2026 amended IAS 7 are marked as "Checked against the IFRS Foundation's own text" in the draft's Section 13, but cannot be independently verified from the attached files alone.


* **Evidence:** Section 1 ("Cash flow statement | Starts from operating profit; interest and dividends reclassified | IAS 7.18(b), 33A, 34A"), Section 7, Section 13, and Section 14 of `ifrs18-transition-manual.md` cite `IAS 7.18(b), 20, 31, 33A, 34A`.


* **Severity:** Medium
* **Suggested fix:** Verify `IAS 7.18(b), 20, 31, 33A, and 34A` directly against the IFRS Foundation 2026 issued text of IAS 7 to confirm exact paragraph numbering and wording before final sign-off.



### 5. Citation Style & Pinpoint Formatting Consistency Across Sources

* **Problem:** The brief requires citations in "the same style as the paper, with a paragraph or page". While the briefing paper uses bracketed inline citations like `[IFRS 18.C1; SECP S.R.O. 2444(I)/2025, p. 1]` and `[EFU, Third Quarter Report 2026]`, the manual uses `[IFRS 18.47, 69]`, `[SECP S.R.O. 2444(I)/2025, p. 1]`, and `[IASB ED/2026/2, p. 4, IN1–IN3]`, but also has non-standard/informal source references in timetable/tables such as `Paper, section 8.2`, `Paper, section 1`, and `Decision 1`–`Decision 8` without citing the underlying paper or decision log entries.


* **Evidence:** In `ifrs18-transition-manual.md`, Section 2's timetable uses `Paper, section 8.2` and `Paper, section 1` in the "Basis" column, and Section 4's mapping table uses `Decision 1` through `Decision 8` in the "Decision" column, whereas `02-manual-brief.md` requires citations in the same style as the paper with a paragraph or page.


* **Severity:** Low
* **Suggested fix:** Standardise inline citations to match the briefing paper's bracketed format and include explicit section/paragraph/page references for internal paper references and decision numbers.

### 6. Unlabelled "Illustrative" Status on Derived / Assumed Figures in Section 10 (Covenant Table)

* **Problem:** Pass-or-Fail Check 4 states that "The illustrative tax rate and the illustrative expense split stay labelled 'illustrative'". In Section 10, the covenant table shows `2,145` vs. `1,965` and headroom `505` vs. `325`, which rely on the unverified loan agreement ("The loan agreement has not been checked, so this is an internal estimate only") and on the expense split (depreciation 280 + amortisation 20 = 300), where the split of depreciation/amortisation in the specified-expenses note includes illustrative figures.


* **Evidence:** Section 10 of `ifrs18-transition-manual.md` labels the narrative as an "internal estimate only", while the table itself does not carry an `(illustrative)` or `(unverified loan terms)` tag on the figures, unlike the Adjusted PAT table in Section 6.1.


* **Severity:** Low
* **Suggested fix:** Explicitly mark the covenant figures/table as `(illustrative / unconfirmed loan terms)` in the table header or caption so there is no ambiguity that they depend on unverified assumptions.



### 7. Minor Discrepancy in Checklist Item 9 Scope vs. Cash Flow Section

* **Problem:** Checklist item 9 in Section 11 states "Cash flow restated; interest and dividend cash reconciled to profit or loss" (`Reporting Accountant; Treasury Accountant`), whereas Section 7 (Step C3) specifies that the supplied data does not explain the interest differences (`395` vs. `410` and `135` vs. `140`) and assigns the Treasury Accountant to reconcile interest from accrued interest balances (and notes dividends paid is `300` vs. dividends received `40` / dividends from listed shares `40`).


* **Evidence:** Section 11 item 9 vs. Section 7 Step C2 and Step C3 of `ifrs18-transition-manual.md`.


* **Severity:** Low
* **Suggested fix:** Clarify checklist item 9 to read "Cash flow statement restated; interest (and any dividend) cash vs. P&L differences reconciled" and match the exact wording of Step C3.