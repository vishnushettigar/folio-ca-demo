# Folio v0.2 browser prototype

[Home](README.md) · [Planned product](SPEC.md)

Public synthetic browser demo. Everything runs in memory. Reload to reset. No authentication, server-side storage, live agents, portal integration, real OCR, return computation or filing. Do not use identifiable data. The historical AY 2026–27 examples illustrate workflows only.

## Manual regression checks

Start with a fresh page for each group. The practice queue includes three sample review cases at different stages and one optional intake. Search and filter apply to the list. Totals cover the three review cases.

| ID | Action | Expected result |
| --- | --- | --- |
| D01 | Filter by Follow-up, In review, Reviewed | Arjun, Priya and Kabir respectively. Search narrows the current filter. |
| D02 | Open Arjun → Needs review | Three pending fields. Income subtotal ₹53,09,800 and separate draft TDS ₹11,20,000. |
| D03 | Open TDS mismatch, inspect highlighted evidence, suggest and reject | Form 16 and 26AS differ by ₹20,000. Draft stays unchanged. |
| D04 | Suggest again and apply | Credit ₹11,00,000. Verification still required. |
| D05 | Verify against evidence | Two open fields plus employer follow-up. No change to income subtotal. |
| D06 | Record sample confirmation | Employer task closes independently and Activity records the action. |
| D07 | Review interest and dividends | Retain ₹85,000 with AIS difference. Match one ₹42,300 dividend with USD 500 gross, USD 50 withholding and synthetic FX information. No monetary change. |
| D08 | Record decisions and verify | Reviewed only when all three verified and employer confirmation recorded. |
| D09 | Activity → TDS event → Reopen & undo | Original credit and employer follow-up restored. History retained. |
| D10 | Select certificate and AIS in Documents, compare, use @Agent and submit a note | Scoped note visible on reopening the interest issue. Proposals are scripted. |
| D11 | New client → default sources → taxpayer-assisted route → confirm portal sample | Four of eight expected extracts collected. No credentials requested. |
| D12 | Choose delegated access | Portal bundle falls back to sample exports. No permission implied. |
| D13 | Equity plan → Add file → workbook sample → approve mapping | Two vesting rows. Open working paper to inspect 12 and 10 shares and verify the source. |
| D14 | Taxpayer view → provide a missing bank sample | Bank amount appears in the working paper. Compare against collected portal evidence. No external message. |
| D15 | Remove a custom source | Checklist reopens and verification resets. Save and resume preserves remaining progress until reload. |
| D16 | Import sample-interest.csv into Arjun's Documents | Choose Day first. Values normalize to 120000.50 and -1200.50. Confirm record is absent from Priya. |
| D17 | Import 31/02/2025 or malformed groups | Mapping blocked. Valid prior-year input stays additional evidence. |
| D18 | Download feedback | Local text file only. Reviewer shares separately. |

## Limits

- The practice queue is illustrative. No real case management, durable comments, multi-user permissions, due-date tracking or scale benchmark.
- The Nisha intake supports a source-level working paper with limited single-amount comparisons. It cannot generate a populated ITR. The portal bundle is simulated. The taxpayer preview runs in the same browser.
- Standard cases use eight prepared extracts. Extra records do not alter their seeded financial totals. Reopening history displays current state. Only three scripted review topics accept notes.
- Local CSV expects UTF-8, simple comma or semicolon headers, 3–20 unique columns and 1–100 rows up to 100 KB. Quote numbers containing the delimiter. Explicitly choose order for non-ISO dates. Only date, description and one value are mapped. No verification of ownership or complete period coverage.
- Readiness labels are illustrative. Production controls, legal review, precision guarantees and independent validation are specified separately.
