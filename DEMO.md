# Folio browser prototype specification

[Home](README.md) · [Planned desktop product](SPEC.md)

Original review baseline `204c0b5`, extended with a single resumable intake. This describes the current [index.html](index.html), including limitations. It is a usability demonstration for a CA interview.

## Scope and state

One browser page renders the entire application. The intake case is separate from the reviewed cases. The initial reviewer is Vikram Kumar, the selected client is Arjun Sharma and the sample case is AY 2026–27, ITR-2. Priya Rao and Kabir Mehta use the same scenario with different figures. Identity labels have no authentication or access control.

Each client has a session-only list of completed issues and an activity log. Switching clients clears document selection and the overview filter, preserves each client's decisions and opens Overview. Reset demo with confirmation or a page reload resets every client. No local database, live portal, AI model, analytics integration or feedback server is included.

## Views and actions

| View | Observable behavior |
| --- | --- |
| Clients | Opens a chooser with pending counts. Recent clients are also available in the sidebar. |
| Overview | Shows gross income, separate TDS credit, proportional income bar, five financial rows, source counts and a review-only filter. Selecting a row opens an extract or issue. |
| Documents | Lists eight prepared extracts with page labels. Each can be viewed individually or selected for comparison. |
| Compare | Toggles extracts independently. Selected cards wrap to available width. Compare TDS records selects Form 16 Part A and Form 26AS. |
| Review queue | Lists unresolved scenarios. The assistant matches a few keywords or offers a scenario chooser. |
| Review summary | Counts preverified and approved fields. Shows pending reviews or a reminder about employer follow-up. |
| Activity | Shows session decisions newest first plus two seeded entries. Selecting an event opens the current issue state. |
| Feedback | Downloads folio-feedback.txt containing the active tab and typed notes. The reviewer shares it separately. |

## Fixture contract

All amounts below are rupees for Arjun. Gross income is the sum of the first four draft fields. TDS is displayed separately. No tax liability is computed.

| Field | Initial value | Sample evidence | Scripted approval |
| --- | ---: | --- | --- |
| Salary | 45,00,000 | Form 16 Part B p.2 | Preverified |
| Capital gains | 6,82,500 | Broker gains p.4 | Preverified |
| Interest | 85,000 | Certificate p.1 and AIS p.6 showing 72,000 | Retain certificate value and record difference |
| Foreign dividends | 42,300 | Dividend statement p.3 and US broker ledger p.8 | Keep one entry |
| TDS credit | 11,20,000 | Form 16 Part A p.1 and Form 26AS p.2 showing 11,00,000 | Set credit to 11,00,000 and mention employer follow-up |

The examples test interface behavior. They do not establish which record should prevail in a real return.

## Manual regression checks

Start from a fresh page unless specified.

| ID | Steps | Expected result |
| --- | --- | --- |
| D01 | Load Overview and toggle Needs review | Gross ₹53,09,800, credit ₹11,20,000, five rows reduced to three pending rows |
| D02 | Open TDS mismatch, suggest a fix and reject | Proposal closes back to evidence. Credit, outstanding count and history are unchanged. |
| D03 | Approve the TDS suggestion | Credit drops by ₹20,000, gross stays fixed, two pending issues remain and Activity records approval. |
| D04 | After D03 switch to Priya and back | Priya has three pending issues. Arjun retains two. |
| D05 | Open the approval in Activity and reopen | Original credit returns. A reversal appears above the approval. |
| D06 | Select certificate and AIS, compare and use @Agent on interest | Both extracts appear. The interest issue opens. Approval keeps ₹85,000. |
| D07 | Type “foreign dividends” in the overview assistant and use the arrow | Dividend proposal appears. Approval leaves gross unchanged. |
| D08 | Resolve all three scenarios and open Review summary | Five verified fields and an employer follow-up reminder. No filing action. |
| D09 | Download synthetic feedback, reload | File contains tab and notes. Review state resets. |
| D10 | Open locally without internet and resize below 980 CSS pixels | Icons still render. Navigation moves above content and the assistant stacks below the table. |

## Known gaps for the reviewer

- Extracts are one-value facsimiles. There is no actual PDF viewer, OCR, spreadsheet grid, search, general file import or page-coordinate highlighting.
- @Agent routes supported fields into fixed reviews. Within a review the selected issue determines the proposal regardless of text. No persistent annotations, arbitrary edits or confidence estimates exist.
- The two preverified fields cannot be challenged in this version. Approval combines applying and verifying. Rejection has no audit event. History cannot reproduce an earlier snapshot.
- Follow-up is a message only. The sample can show Reviewed with a discrepancy outstanding. The planned release separates these states.
- The UI is desktop-oriented. Full keyboard navigation, narrow screens, accessibility and large document sets need testing. This page is unsuitable for real records.

## Intake extension

New client opens a four-step dialog for Nisha Iyer. Resume intake returns to the last step until refresh. The fixed portal checklist groups prefill, AIS, TIS and Form 26AS for the walkthrough. This grouping makes no claim that one portal permission can retrieve all four. Optional sources are employer, bank, equity plan and foreign broker. Simulated sign-in, restricted delegation and manual bundles never contact providers. Requests are previews only. The intake stops before computation.

Custom CSV is a real browser-only mapping exercise with simplified parsing. Use UTF-8 comma-delimited synthetic data up to 100,000 bytes with 3–20 distinct headers and 1–100 data rows. Select ISO date, description and numeric value. Choose a type and unit. The preview preserves original rows and emits normalized rows with a source row index. Header matching is heuristic. PDF and workbook samples are prepared arrays. Approval attaches evidence without altering return totals. Case-specific records are discarded on reload. No actual taxpayer identity, account, completeness or tax checks run.

| ID | Steps | Expected result |
| --- | --- | --- |
| D11 | New client, default sources, taxpayer-assisted route, confirm portal sample | Four of eight records collected. Inspect shows unverified samples. |
| D12 | Choose delegated access and check portal actions | Manual sample exports available. No portal password field. |
| D13 | Add sample vesting CSV under Equity plan and approve | Two share rows, one checklist item collected. Removing reopens it. |
| D14 | Submit invalid date then a valid prior-year bank record | Invalid mapping blocked. Prior-year evidence attached without completing the item. |
| D15 | Save and resume, then refresh | Progress survives close only. Draft request never sends anything. |
| D16 | Add custom evidence in Arjun's Documents, then open Priya's | Arjun's evidence absent. No financial totals change. |
