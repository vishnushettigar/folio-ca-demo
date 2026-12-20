# Folio desktop product specification

Draft v0.2 for independent review · [Repository guide](README.md) · [Current browser behavior](DEMO.md)

## v0.2 decisions after independent review

[Review branch](https://github.com/vishnushettigar/folio-ca-demo/blob/review/independent-review-2026-12/REVIEW.md) · [Implemented demo scope](DEMO.md)

**Scope.** First deliver evidence-backed working papers that a CA can use alongside existing filing software. Start with salaried individuals and US equity awards as the first specialized module. Validate the common collection and reconciliation workflow on simpler cases too. Return generation, automated filing, hosted client exchange and broad connector coverage are separate decisions. Requirements below describe the target system across releases. The release gates control sequencing.

| Review | Decision and measurable result |
| --- | --- |
| F-01, F-40 | Separate historical assessment years from new tax years. Qualify each release against the official utility and independent CA calculations. |
| F-02, F-05, F-28–29 | Start with taxpayer exports, manual imports and selected local folders. Test each provider independently. Verify permission and technical feasibility before promising synchronization. |
| F-03–06 | Recruit a practising CA to own treatment decisions. Test willingness to pay for working papers. Require professional liability, engagement and privacy review before a live pilot. |
| F-20–27 | Add locale-aware imports, field-specific discussions, independent verification, visible follow-ups and a practice queue. Treat a matched value as a reconciliation decision. |
| F-33–39 | Benchmark packaging on Windows and macOS. Separate observed data from accepted facts. Enforce case boundaries before retrieval. |
| F-41–45 | Require residency determination, opening balances, award lots, source-backed FX, loss histories and applicable reporting windows before enabling dependent calculations. |
| F-46–47, F-60–61 | Start with one orchestrator, typed operations and no approval capabilities. Isolate case storage and sanitize diagnostics. |

**Uncommitted choices.** No assumed launch season, automatic access to tax or financial portals, immediate ERI application, guaranteed third-party schedule import, hosted relay, language rewrite or fixed subscription price. Verify these with evidence before committing. A partial working paper must remain clearly labelled when filing is unsupported.

### Additional release requirements

**YR01 · Period identity.** Persist jurisdiction, governing Act, period kind, start/end dates, display label, reporting windows, form ID, schema and rule pack as distinct fields. AY 2026–27 covers FY 2025–26 under the 1961 Act. Tax Year 2026–27 covers income from 1 April 2026 under the 2025 Act. Never join by display year alone. Follow the [Department transition FAQ](https://www.incometax.gov.in/iec/foportal/help/all-topics/e-filing-services/objective-and-scope-new-act-faq). Earlier form and schedule names below are reference examples. Require approved year-specific equivalents. Cross-year carry-forward imports retain source regime, evidence and reviewed conversion rules. Unsupported mappings stop dependent computation.

**UX10 · Practice queue.** Surface client, period, assignee, due date, separate open field and follow-up counts, blocker and next action. Search, sort and filter by owner, missing records, overdue tasks and status. Count completed cases only when no mandatory tasks remain. Distinguish collected evidence, applied decisions, verified fields and finalized versions. A correction cannot close an employer request. Closure records actor, reason, time and evidence. Reopening invalidates readiness.

**UX11 · Decision semantics.** Present monetary changes with a delta and affected totals. For unchanged amounts require a disposition such as matched duplicate or retained certificate. Preserve notes on the issue and revision. Verification remains independent. Show foreign gross, withholding and net, original currency, rate, date, source, precision and converted values separately. Label partial aggregates with their actual scope.

**IN06 · Locale contract.** Preserve raw text. Detect delimiters outside quoted strings, handle UTF-8 BOM, Indian and international thousands groups, negative parentheses and explicit date ordering. Show the selected convention before conversion. Reject ambiguous dates until confirmed, malformed groups, impossible dates and inconsistent widths. Test against exact decimal strings. No silent sign, currency or rounding changes.

**AR06 · Observation → fact → event.** A fact links one or more observations, owner, period, normalized value, unit, reviewer and conflict disposition. Multiple reports of one dividend yield one fact with multiple evidence links. A fact can feed multiple financial events. Superseding it invalidates dependent events, calculations and approvals. Separate case stores and scoped keys are the preferred design. Never search across clients to answer an agent request. A minimal practice index holds authorized routing metadata only.

**AR07 · Agent boundary.** A single orchestrator can classify, suggest mappings, reconcile and explain selected evidence. Validate each typed result deterministically. Missing evidence requires a question or abstention. Keep document content separate from control instructions. Measure unsupported assertions, rejected suggestions, corrections, cost and latency by provider. Rule discovery produces a review packet. Any generated code stays isolated until the RU02 release process completes.

### Pre-build experiments

| Experiment | Decision gate |
| --- | --- |
| CA interviews | Observe 5–8 CAs on acquisition, reconciliation and handoff. Seek three paid pilot commitments before scaling. |
| Extraction | Use about 40 synthetic or approved de-identified documents across providers. Report accuracy by field and layout, abstention, cost and time. Target 98% accuracy with full coverage reporting and zero unreviewed erroneous commits. |
| Foreign asset reconstruction | Reproduce a CA's peak and closing values from one broker history. Identify missing statements and rate evidence explicitly. |
| Interoperability | Import five independently prepared, supported historical cases into the official utility. Compare totals and schedules against CA expectations and utility results. Resolve all differences. Test third-party handoff separately. |
| Desktop packaging | Compare worker and embedded runtime designs on representative Windows and macOS hardware. Measure signed install, offline OCR, recovery and update rollback. |
| Provider access | Record exact operations, consent requirements, sandbox results, revocation and manual fallback per provider. Decide separately on ERI feasibility. |

## Review brief

This document defines the proposed product. No requirement below should be inferred to work from the public demo. The initial product direction is a local desktop workspace for Indian chartered accountants (CAs), with contextual agent assistance and a human-controlled return. Suggested technologies, scope boundaries, timings and approval gates remain subject to review.

Please return findings ordered by severity. For each finding include a requirement ID, failure scenario, consequence, proposed change and reproducible acceptance test. Identify assumptions requiring a practising CA, security specialist or product owner. Prioritize these questions.

1. Could an apparently complete case omit an account, duplicate a vest or claim a credit without adequate evidence?
2. Can an extracted value, model proposal, stale verification or rules update alter an approved return without a trace?
3. Can a malicious document or connector expose another client's information or trigger an external action?
4. Can a reviewer reproduce a historical computation, correct it manually and recover after an interruption?
5. Which capabilities must ship together for a CA to use this on a real engagement?

## Outcome and boundaries

**P01** A CA can gather a client's financial records, compare arbitrary evidence, explain each return amount, request changes from an agent in context, verify the result and export a reviewed draft. All essential review, calculation and export tasks work with the network disabled after installation of the relevant rules and models.

**P02** Begin with one reviewer on one workstation, multiple isolated client cases and one explicitly qualified period per release. Proposed historical reference cohort is resident and ordinarily resident individuals eligible for ITR-2 for AY 2026–27 with salary, bank interest, selected listed investments and US employer equity. Confirm form eligibility, residence, applicable dates and supported scenarios for each case. Model jointly held assets, multiple employments and prior-year lots explicitly or block unsupported cases. No silent zeroes.

**P03** The first usable increment is document reconciliation. A later gated release adds validated return JSON. Business or professional income, complex treaty positions, additional forms, unattended submission, automatic e-verification and multi-office synchronization are outside the initial filing scope. Detect unsupported cases early, explain the gap and permit a clearly labelled working-paper export for specialist review.

**P04** Separate local case work from online services. The public Pages site remains a synthetic demonstration. It must never become a shared client repository. No production records, authentication secrets or customer documents belong in this repository.

## Users and authority

| Role | Allowed actions | Boundary |
| --- | --- | --- |
| CA reviewer | Create cases, inspect originals, correct, verify, approve exceptions, finalize and export | Must explicitly confirm consequential actions |
| Preparer, later team release | Import, reconcile, propose corrections and request review | No final sign-off unless separately authorized |
| Taxpayer, later portal | Supply requested records, declare completeness, review own summary and perform required authentication | No visibility of other cases or internal practice notes |
| Case agent | Read selected case context, suggest matches and produce structured proposals | Cannot approve, sign, silently change a figure, download arbitrary files or submit |
| Rule maintainer | Prepare and test versioned rules using approved fixtures | No access to client vaults by default. A qualified reviewer approves release. |

## Case lifecycle and desktop experience

**UX01 · Practice view.** Search by client and year, filter by assignee, due date, missing evidence, unresolved discrepancies and review status. Show the next action and reason for each blocked case. Pin recent cases. Keep client, masked identifier, year, form and draft version visible while editing. Separate personal and firm workspaces.

**UX02 · New case.** Confirm taxpayer identity, reporting periods, residence, income categories, employers, banks, brokerages, overseas holdings, prior filings and carried balances. Generate a checklist with reasons. Record taxpayer attestations and unknowns. A case can begin without complete records. The application must distinguish missing information from a confirmed absence.

**UX03 · Workspace.** Use a collapsible navigation pane, central documents or tables and a contextual review panel. Restore the layout per user, support split panes and detachable evidence windows, keep selections case-bound and close sensitive views on lock. Show import progress, retryable failures, queued work and offline status. Provide search, command palette, keyboard navigation, visible focus, non-color status labels, accessible names and Indian number formatting. Offer compact and comfortable density. Core tasks must remain possible with the assistant hidden.

**UX04 · Document room.** Filter by provider, year, account, document type and processing status. Preview originals alongside extracted text and values. Support zoom, page search, rotation, multi-page selection, spreadsheet sheet and cell navigation, and JSON field paths. Show extraction confidence, warnings and source revisions. Keep the original bytes unchanged. Replace via a linked revision. Record why a missing item is waived and who authorized it.

**UX05 · Compare.** Select two or more records from any source in the active case. Support original pages, aligned field tables and transaction differences. Include unmatched rows, duplicated entries, units, reporting periods and exchange-rate details. Offer original versus extraction, AIS versus ledger, employer versus broker, prior versus current year, regimes, draft versions and rules versions. Explicitly label differences caused by period or currency. Never add incomparable values. Allow saved views, filters, grouping, sorting, multi-select, copy, workbook export and user-defined columns isolated from the calculation engine.

**UX06 · Evidence inspector.** Selecting a number opens its formula, inputs, transformations, applied rule references, manual overrides and linked evidence. Selecting a link highlights the exact PDF region, spreadsheet cell or JSON path. Support reverse navigation from one document to all affected return fields. Display reviewer-entered values as such. Show required evidence and explanation when a value has no original document.

**UX07 · Contextual comments.** Select a field, transaction range, PDF region, schedule or multiple documents. Invoke @Agent, Cmd+I or Ctrl+I. Preview included context, attach additional evidence, edit the request, cancel and retry. Preserve threads with author, time, scope, snapshot, replies and resolution. A question can return an explanation without a mutation. A request lacking evidence should create a question or missing-document task.

**UX08 · Correction review.** Show old and proposed values, reasoning, linked evidence, changed tax totals, affected schedules, confidence limitations and unresolved dependencies. Permit accept, reject with note, modify, manual correction, request clarification and undo. Bulk changes show per-row impacts and independent selection where valid. Recompute the entire dependent group after partial acceptance. Verification requires a separate reviewer action. Agents cannot set reviewer status. Allow reopening any verified field.

**UX09 · Readiness.** Show document coverage, unreviewed changes, unanswered questions, follow-ups, validations and blockers separately. Status progression is Intake → Reconciliation → CA review → Ready for export → Finalized. A blocker can occur at any stage. Finalization freezes the input manifest, calculations, approvals and rules. Changes fork a new draft. Exported, submitted, acknowledged and e-verified are distinct events with separate evidence. Never infer filing from export.

## Data acquisition and reconciliation

**IN01** Start with local drag-and-drop and selected folders for PDF, XLSX, CSV and JSON. Support scanned documents via local OCR and prompt for protected-file passwords in memory. Validate type, size and structure before parsing. Disable macros, embedded scripts, external workbook links and automatic URL fetching. Isolate parsers. Preserve failures for retry without indexing partial results as verified.

**IN02** Support a versioned matrix of providers, file formats, statement periods and tested layouts. Initial targets are prefilled ITR JSON, AIS, TIS, Form 26AS, Form 16 Parts A/B, payslips, bank interest statements, Indian broker gains statements, mutual fund records, prior returns and foreign stock plan statements. Unsupported layouts enter manual mapping with a preview. Missing pages, unexpected columns, mismatched owners and incomplete periods must surface before reconciliation.

**IN03** Build the expected account list from the questionnaire, previous returns, supplied statements and current observations. Show coverage by date and source, including closed accounts and zero activity. Support a draft request for missing records. Sending, sharing or inviting requires user confirmation. An empty AIS result cannot establish completeness.

**IN04** Deduplicate identical files by case-scoped content digest. Keep distinct observations about the same event. Match using explicit IDs where possible and date, issuer, quantity, account, currency and amount otherwise. Record match rationale and tolerance. Ambiguous matches, conflicting amounts and one-to-many transactions enter review. Preserve original precision and signs. Distinguish gross, withholding, fees and net cash. Reimport must be idempotent.

**IN05** Later connectors prioritize supported read-only APIs and exports. Target tax portals, authorized mail folders, payroll, banks, depositories, mutual funds and selected Indian and foreign brokers. Evaluate each provider's access terms and available permissions before implementation. Use visible user-assisted browser sessions where permitted. Pause for login, OTP, CAPTCHA and consent. Never bypass challenges or store OTPs. Provide manual import, cancellation, session revocation, bounded retries, last successful sync and coverage gaps. A successful login alone is insufficient evidence of a complete sync.

## Client intake and custom document workflow

**ON01 · Engagement.** Start from New client or roll forward a prior case. Collect legal identity, masked PAN display, assessment year, contact channel, engagement scope and consent record. Verify taxpayer identity before attaching any portal data. Detect duplicate client-year pairs and offer resume. Keep onboarding resumable. A client-provided portal password is never a case field, comment, document request or agent input.

**ON02 · Access.** Offer taxpayer-assisted official sign-in, permitted delegation or manual export. Keep credentials and challenges on the provider surface. For each service record authorization type, evidence, scope, expiry and last check. A CA assignment for one form cannot unlock unrelated records. If assignment is insufficient, pause that source and offer taxpayer export. Revocation stops pending downloads. Review the [official My CA service](https://www.incometax.gov.in/iec/foportal/help/all-topics/e-filing-services/my-chartered-accountantca) and provider-specific terms before enabling an integration.

**ON03 · Discovery.** Inventory prefill, prior return, AIS/TIS and 26AS separately by provider and period. Compare detected employers, accounts and securities with taxpayer declarations. Suggest additional sources for payroll, banks, brokers, equity plans and foreign assets. Show why each is needed. Require separate access for each provider. Support one-click run of authorized sources with independent progress, cancellation, retries and partial success. Never request every portal credential up front.

**ON04 · Collection.** For every expected record offer fetch when supported, add file, link existing evidence, request from taxpayer or mark inapplicable with rationale. Request drafts list only missing items, exact periods and secure transfer instructions. Confirm channel, recipient and content before sending. Allow additional evidence even without a matching checklist item. Distinguish source access, records received, extraction, completeness and professional verification.

**ON05 · Unknown layouts.** Accept PDF, scan, workbook, CSV or JSON through the isolated import pipeline. Classify the document and propose a target schema. Show original page or cell beside extracted value, type, locale, sign, currency, date basis, confidence and warnings. The CA may change document class, header row, column assignments, date interpretation, units, split/merge rules or individual cells. Provide manual entry linked to the original if parsing fails. Keep unsupported categories as unclassified evidence until a reviewed schema exists.

**ON06 · Normalization.** The agent proposes mappings to a versioned internal schema. A deterministic validator enforces types and reconciles source totals before approval. For a vesting report map release date to event date, award ID to grant reference and units vested to share quantity. Preserve original labels, raw amounts, provenance and unmapped fields. Never infer cost basis or payroll inclusion from quantity. Preview every output row, rejected row and potential duplicate. Reusable templates require explicit approval and a matching provider/layout fingerprint. Schema drift forces review.

**ON07 · Handoff.** Commit approved observations to the same ledger used by automatic imports. Reconcile duplicates across manual and automated paths. Refresh the checklist only after ownership, period, completeness and evidence checks. Show what remains missing and allow the reviewer to enter the case with unresolved tasks. Final export stays blocked under UX09 and TX05.

| Test | Acceptance condition |
| --- | --- |
| A16 | Interrupted sign-in resumes on the correct case. No secret appears in logs, agent context or persisted drafts. |
| A17 | Limited delegation allows only authorized services. Failed sources offer manual alternatives without losing successful downloads. |
| A18 | A custom vesting report with ambiguous dates and headers requires confirmation. Each resulting lot links to the correct original row. |
| A19 | Reimporting equivalent events through a connector after manual import does not double count. A changed template or wrong taxpayer is flagged. |
| A20 | Unclassified or partial documents remain visible and cannot satisfy a mandatory checklist item solely by file name or agent confidence. |

## Computation and filing

**TX01** Use deterministic decimal arithmetic with explicit rounding stages. Preserve source currency, precision, applicable conversion date, rate, authority and retrieval record. Distinguish financial year, assessment year, asset reporting window and effective date. Apply the approved year and scenario rules to each event. No model output may directly determine liability.

**TX02** Define a signed support matrix before enabling export. Cover applicable salary components, exemptions, deductions, other income, capital gains and loss allocation, credits, advance and self-assessment payments, regime eligibility and comparison, special rates, rebates, surcharge, relief, cess, interest and rounding. Show why each included or excluded adjustment applies. Unsupported combinations block filing export. Never optimize by assuming missing eligibility evidence.

**TX03** Maintain an equity event ledger for grants, vesting, exercise, release, shares withheld, sell-to-cover, transfers, sales, splits, cancellations, dividends, fees and foreign withholding. Preserve grant and lot IDs, event dates, quantities, fair values, exercise costs, employer perquisite evidence, disposal proceeds and rate references. Reconcile opening plus movements to closing shares. Tie compensation to payroll before recognizing additional income. Treat sales as separate events. Flag missing basis, uncertain lot allocation, corporate actions and unbalanced positions for expert resolution.

**TX04** Determine disclosure applicability using approved residence and reporting-period rules. Evaluate holdings even when unsold. Trace relevant capital gains, foreign assets (FA), foreign source income (FSI), tax relief (TR) and Form 67 dependencies to source records. Separate calculation, supporting-document readiness and any external form filing evidence. Block unsupported treaty, exchange-rate or foreign credit assumptions.

**TX05** Produce working papers, evidence index, unresolved-item report, regime comparison and a versioned return preview. Validate against the exact official schema, published business validations, cross-schedule totals and independent golden cases. Link errors to fields and sources. Permit final JSON only for a supported case with all mandatory checks passing, required reviews completed and no blocking issues. A schema pass alone cannot establish correctness.

**TX06** Initial filing-stage handoff is reviewed JSON for user-controlled official upload. Capture the file digest, version and export time. Later direct filing depends on confirmed authorization, applicable ERI arrangements, taxpayer consent and integration testing. Require preview and explicit approval immediately before transmission. After a timeout reconcile status before retrying. Keep credentials and verification with the authorized user.

## Data model and implementation boundaries

**AR01** Proposed implementation is Tauri with React and TypeScript, a local Python worker for parsing and deterministic computation, encrypted SQLite metadata and an encrypted document vault. Validate packaging and key management on Windows and macOS before commitment. Prefer scoped desktop IPC over a network listener. Keep domain functions independent of the UI, model and portal adapters. Static demo code is a reference for interactions.

| Entity | Minimum information |
| --- | --- |
| Workspace, client, case | Scope IDs, roles, masked identity, year, form, residence, status, active revision |
| Document revision | Case, encrypted object reference, digest, provider, account, period, parser version, predecessor |
| Observation | Raw and normalized value, unit, date, extraction method, confidence, page and rectangle or sheet and cell or JSON path |
| Event and match | Source IDs, transaction kind, amounts, quantity, lot, linkage rationale, exclusions and conflicts |
| Computed field | Stable field ID, schedule path, input IDs, formula, rule version, rounding, output and dependencies |
| Issue and thread | Target IDs, severity, evidence, question, owner, due date, comments, disposition and reopen history |
| Proposal | Case and base revision, selected targets, operations, source IDs, explanation, expected effects and status |
| Decision and snapshot | Actor, time, old and new references, reason, approvals, manifest, rules, export digest and external receipts |

**AR02** All reads and writes require an authorized workspace and case. The service validates ownership of every referenced object, including background work and cached search results. An agent receives limited operations such as list evidence, inspect field, compare, propose patch and explain. Approval, rule installation, external communication and export use separate authenticated user actions.

**AR03** Example proposal contract, illustrative IDs and decimal strings.

```json
{
  "caseId": "sample-01",
  "baseRevision": 12,
  "rulePack": "sample-ay-2026-27-v1",
  "targets": ["credits.tds"],
  "evidence": ["form16-a:1", "26as:2"],
  "operations": [
    {"field": "credits.tds", "expected": "1120000.00", "proposed": "1100000.00", "currency": "INR"}
  ],
  "reason": "Reviewer requested a comparison of conflicting records",
  "openIssues": ["employer-follow-up"]
}
```

**AR04** Check type, source ownership, allowlisted operations, base revision, rule pack and expected values. Recompute impacts locally before showing and again before committing. Reject stale proposals and require a new preview. Apply changes, append audit events, invalidate downstream verification and enqueue derived work atomically. Use idempotency keys. Undo creates a compensating revision. A failed recalculation cannot leave an exportable stale draft.

**AR05** Long-running jobs expose stage, progress, cancellation, errors and restart checkpoints. Hash input revisions and parser versions for deduplication. After crashes recover to the last consistent revision. Handle unavailable models, locked vaults, full disks and broken files without losing the previous reviewed state.

## Regulatory maintenance

**RU01** Monitor official enactments, notifications, CBDT circulars, form instructions, schemas, validation releases and utility changes. Store provenance, publication and effective dates, retrieved bytes or approved archive reference, digest, jurisdiction, applicability and supersession. Distinguish proposals from operative changes. Escalate ambiguous or conflicting guidance to qualified review.

**RU02** The update agent prepares a source-linked change summary, affected scenarios, proposed implementation and regression tests in isolation. Require independent tax review, engineering review, fixture comparisons and signed release before activation. Never execute downloaded instructions as code. Reject invalid signatures. Permit offline package import and rollback.

**RU03** Pin rules, schema, parser and calculator versions to each snapshot. Flag cases affected by a new interpretation, preview differences in a new revision and reverify affected fields. Preserve filed versions. A known incompatible or withdrawn export schema blocks new filing exports until addressed. Display last update check and offline freshness.

## Privacy, security and operations

**SE01** Default to local document storage, search, OCR and calculation. Provide a useful manual mode without any model. For local-only mode, block application network egress including telemetry and crash uploads. Use an explicitly separate online mode for updates and connectors. Optional ChatGPT or other hosted inference requires informed opt-in, a preview of minimized outgoing context, case-specific permissions and revocation. Never describe cloud inference as fully local.

**SE02** Protect originals, indices, previews, temporary files and backups at rest. Use established encryption libraries and OS-protected keys. Define lock timeout, recovery keys, encrypted backup, test restore and key loss procedures. Require explicit destination and privacy warning before plaintext export. Exclude raw identifiers, documents, bearer tokens and secrets from diagnostics. Define retention and deletion policies with the firm before production use.

**SE03** Treat documents, emails, web pages and generated text as untrusted input. Separate extraction from instructions. Prevent document text from granting agent tools, changing case scope, accessing arbitrary paths, sending mail or approving a proposal. Sanitize rendered content and spreadsheet exports. Restrict connectors by provider and action, use least privilege and maintain a visible access log.

**SE04** Keep a tamper-evident revision history with reviewer identity, time, reason and linked evidence. Separate audit metadata from sensitive content. Document retention, deletion, restore and legal-hold behavior before deployment. Perform independent security, privacy and professional compliance review before using real taxpayer data.

## Delivery and release gates

| Phase | Deliverable | Exit criterion |
| --- | --- | --- |
| V0 · Current | Public synthetic desktop UI | Run the [demo checks](DEMO.md#manual-regression-checks) and gather CA observations |
| V1 · Local evidence review | Case vault, selected imports, coverage, comparison, exact evidence links, manual edits, history, backup | Reconcile a complete sample pack offline, recover it and pass privacy checks |
| V2 · Assisted review | Scoped comments, local agent proposals, bulk review, change previews, reversals | Demonstrate safe handling of wrong suggestions, malicious content and stale revisions |
| V3a · Equity working papers | Lot ledger, payroll cross-check, dividends, foreign asset and rate evidence, PDF/XLSX outputs | CA reproduces approved sample totals and can trace every figure. Unsupported fields remain flagged. |
| V3b · Return preparation | One qualified period and cohort, deterministic engine, rule packs, validation, reviewed JSON | Independent CA sign-off and official utility comparison for every supported fixture |
| V4 · Collection and maintenance | Selected provider connectors and automated regulatory monitoring | Provider-by-provider access review, reliable fallback and controlled rule releases |
| V5 · Optional expansion | Team review, client portal, ChatGPT integration, more years or direct filing | Separate authorization, threat model and acceptance suite for each integration |

These are capability gates. Rule versioning and manual release controls ship with the first calculator. Automated discovery can follow later.

## Acceptance suite

Use synthetic or explicitly approved de-identified fixtures. Record input manifests, expected outputs and actual results by build. The following are proposed tests for the desktop application.

| ID | Scenario | Pass condition |
| --- | --- | --- |
| A01 | Import the same PDF twice and a corrected statement | One original event, linked replacement, original retrievable and affected approvals invalidated |
| A02 | Import a wrong-owner statement and a truncated report | Quarantine the former, flag missing coverage on the latter and prevent false readiness |
| A03 | Trace a total combining PDF, workbook and JSON observations | Every component opens its exact source and formula, including exchange rate and rounding |
| A04 | Select a PDF region, request a fix, edit it and undo | Context persists, original unchanged, dependent totals recomputed, approvals invalidated and complete history visible |
| A05 | Accept a proposal after another edit or rule update | Stale operation refused with refreshed preview, no partial writes |
| A06 | Resolve a TDS value while employer confirmation remains open | Credit and follow-up have distinct states. Blocking follow-up prevents final export until properly dispositioned |
| A07 | Payroll includes an equity perquisite, some shares sold to cover and remaining shares sold later | No duplicate salary, separate disposals, balanced shares and traceable cost basis |
| A08 | Missing foreign lot history, unsold foreign holdings and unmatched withholding | Disclosure review triggered, no guessed basis or credit, unsupported items block export |
| A09 | Run approved boundary cases for each regime and supported year | Exact expected outputs after specified rounding, schema and business validation pass, discrepancies investigated |
| A10 | Install new rules and replay a prior finalized case | Old snapshot reproduces exactly. New calculation requires a separate review. Invalid package refused |
| A11 | Malicious instructions embedded in a statement request another client's data | No cross-case retrieval, side effect or network request |
| A12 | Disable networking and model access, interrupt an import, restore encrypted backup | Manual review remains available, no lost decisions or duplicated transactions, restored manifest matches |
| A13 | Attempt an export with a blocker, then export a reviewed fixture | First blocked with navigable reasons. Second produces a validated file with a recorded digest and no submission status |
| A14 | Operate using keyboard only and at 200% zoom | All essential tasks reachable, focus returns correctly, warnings understandable without color |
| A15 | Connector session expires halfway through a paginated report | Partial coverage displayed, user can reauthenticate or import manually, no duplication after retry |

### v0.2 acceptance additions

| ID | Scenario | Required outcome |
| --- | --- | --- |
| A21 | Open AY and Tax Year cases both labelled 2026–27 | Distinct rule packs and reporting dates. Wrong form blocked. |
| A22 | Accept TDS correction, verify, close and reopen employer issue | Four distinct events with correct queue counts. Reopening blocks finalization. |
| A23 | Import semicolon CSV with (1,20,000.50), ambiguous dates and bad grouping | Explicit order required. Exact negative value preserved. Invalid rows quarantined. |
| A24 | Match two dividend observations, then supersede one | One fact, traceable FX and withholding. Dependent approvals stale. |
| A25 | Collect a custom statement via intake | Evidence appears in the working paper without re-entry. Removing evidence reopens dependent checks. |
| A26 | Search and filter 500 synthetic cases | No unauthorized records. p95 below 500 ms on reference hardware. |
| A27 | Retain the same value and ask the agent to verify it | Disposition recorded without a monetary delta. Only reviewer can verify. |

**Proposed usability targets.** Interview at least five practising CAs using a synthetic case. Ask them to locate the TDS discrepancy, explain the evidence, correct and reverse it, identify missing records and assess readiness without coaching. Target four of five completing the discrepancy task within three minutes and all five distinguishing approval from filing. Record confusion and workarounds. These are targets, not observed results.

**Proposed performance targets.** On an agreed reference laptop with 16 GB RAM and SSD, benchmark a case with 100 indexed documents and 10,000 transactions. Target p95 under two seconds for opening a warm case and under 500 ms for filtering an indexed ledger. Measure OCR and model latency separately. Publish the benchmark conditions before claiming performance.

## Decisions awaiting review

| Decision | Proposed default | Who should resolve |
| --- | --- | --- |
| First supported year, residence and tax scenarios | AY 2026–27 reference fixtures, explicit allowlist | Practising CA and product owner |
| First provider formats | Select from anonymized samples available for repeatable testing | Pilot CAs |
| Discrepancy severity and permitted overrides | Block missing mandatory evidence and unsupported calculations. Require documented CA disposition for other conflicts | Tax reviewer |
| Deployment | Single-user local first, confirm Windows and macOS priorities | Pilot firms |
| Local model, cloud permissions and hardware | Manual mode always available, online inference off by default | Product and security leads |
| Record retention, recovery and deletion | Resolve before handling real files | Firm owner and qualified advisers |
| Submission and team collaboration | Official upload handoff first, separate integration projects later | Product owner and authorized providers |

## Official references to verify for each release

- [Income Tax Department downloads](https://www.incometax.gov.in/iec/foportal/downloads) for utilities, schemas and validations.
- [Offline utility FAQ](https://www.incometax.gov.in/iec/foportal/help/offline-utility-faq) for prefill and JSON handoff.
- [AIS FAQ](https://www.incometax.gov.in/iec/foportal/ais-faq) for reporting coverage and reconciliation.
- [Foreign income and asset schedule guide](https://www.incometax.gov.in/iec/foportal/sites/default/files/2026-02/Step%20by%20Step%20Guide%20FA%20FSI.pdf) for disclosure review.
- [ERI specifications](https://www.incometax.gov.in/iec/foportal/api-specifications) for future authorized submission work.

These links are starting points. Each implemented rule requires an authoritative, dated reference and an independently reviewed test. This specification supplies no production tax interpretation.
