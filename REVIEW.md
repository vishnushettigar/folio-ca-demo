# Folio: independent product, architecture and domain review

**Reviewed:** repository `vishnushettigar/folio-ca-demo` at commit `f3fb419` (README, SPEC.md draft 0.1, DEMO.md, `index.html`, `sample-vesting.csv`), and the live prototype at `https://vishnushettigar.github.io/folio-ca-demo/`
**Review date:** 20 December 2026
**Reviewer stance:** independent and deliberately critical. Where the existing design is sound, this review says so briefly and moves on.

> **How to read this document**
> - **[Verified]** means I checked it myself, either in the code, by running the prototype in a browser, or against a cited source.
> - **[Source: secondary]** means the claim comes from reputable commentary or the press, not a primary government text. Check it against the gazette, CBDT notification or vendor documentation before you build on it.
> - **[Assumption]** means it is my professional judgement or an estimate. Validate it with pilot CAs or experiments.
> - Spec requirement IDs (P01, UX05, TX03 and so on) refer to SPEC.md. Demo checks (D01–D16) refer to DEMO.md. Findings are numbered **F-01…** and are referenced from the roadmap.
> - Nothing in this review is tax advice. Every tax-rule statement must be confirmed by a qualified CA against the operative text for the relevant tax year before it is implemented.

---

## Contents

1. [Executive summary](#1-executive-summary)
2. [Product viability assessment](#2-product-viability-assessment)
3. [Critical blockers](#3-critical-blockers)
4. [Detailed UI/UX audit](#4-detailed-uiux-audit)
5. [Missing functional requirements](#5-missing-functional-requirements)
6. [Technical architecture review](#6-technical-architecture-review)
7. [Recommended architecture with diagrams](#7-recommended-architecture-with-diagrams)
8. [Agent architecture recommendations](#8-agent-architecture-recommendations)
9. [Tax domain and regulatory gaps](#9-tax-domain-and-regulatory-gaps)
10. [Security and privacy assessment](#10-security-and-privacy-assessment)
11. [Competitive analysis](#11-competitive-analysis)
12. [Prioritized implementation roadmap](#12-prioritized-implementation-roadmap)
13. [Estimated development effort and operating costs](#13-estimated-development-effort-and-operating-costs)
14. [Suggested additions and corrections to SPEC.md](#14-suggested-additions-and-corrections-to-specmd)
15. [Open questions requiring decisions](#15-open-questions-requiring-decisions)
16. [Final recommendation](#16-final-recommendation)
17. [Sources](#17-sources)

---

## 1. Executive summary

**The thesis is right. The plan is too broad, and its target year is already obsolete.** The SPEC is unusually disciplined about trust boundaries. It separates evidence from proposals from approvals, uses deterministic arithmetic, keeps agents out of approval, and keeps export distinct from filing. Those instincts are the product's real moat, so keep them. The weakness is that the 11 stated objectives describe a decade of work by a funded team, while the spec gives no commercial wedge that a solo developer can ship before the next filing season.

**The five things that matter most:**

1. **The law changed under the spec. (Critical, F-01.)** The Income-tax Act, 2025 has been in force since **1 April 2026**. It replaces "previous year / assessment year" with a single "tax year", renumbers sections and rules, and comes with new rules and forms. [Source: secondary] One example: commentary reports that Form 67 for foreign tax credit becomes Form 44 under the 2026 Rules, and the SBI TTBR conversion rule moves from Rule 115 to Rule 206. SPEC P02 targets **AY 2026–27**, which is FY 2025–26 under the 1961 Act. Its original due date was 31 July 2026 and its belated-return window closes on **31 December 2026**, 11 days from today. **The first season Folio could actually serve is the April–July 2027 filing of Tax Year 2026–27 under the new Act.** Folio must also keep the 1961 Act for revised and updated returns, carried-forward losses, notices and earlier years. A dual-law engine is a first-class requirement, not an edge case.

2. **"Automatically aggregate documents from portals" is mostly not feasible as specified. (Critical, F-02.)** [Verified] Official programmatic access to the Income Tax portal exists only through the **ERI framework**. Type 2 ERIs get APIs for login, adding clients with taxpayer consent, filing, e-verification and acknowledgements. That requires registering as an intermediary and a due-diligence certificate from a CISA/ISA. [Verified] The Account Aggregator network admits only **FIUs regulated by a financial-sector regulator**, and a CA firm or tax-software vendor is not one. Employers, Indian brokers and US stock-plan administrators (Morgan Stanley at Work/E*TRADE, Fidelity, Schwab) offer **no third-party tax-data API** [Assumption, based on public developer documentation]. Scripted portal sessions are brittle, can conflict with site terms, and run into CAPTCHAs that you must not bypass. The realistic intake is: **taxpayer upload + email/folder ingestion + official JSON downloads (AIS, TIS, prefill) + ERI later.**

3. **Do not try to replace CompuTax in year one. (Critical, strategy, F-03.)** Incumbents charge roughly **₹5,000–₹15,000 per year per licence** [Source: secondary, listing sites]. They have maintained schemas, validations and utilities for 15+ years and cover every ITR form, TDS, and in many cases GST and audit. A solo developer cannot reach feature parity, and CAs will not run two full filing systems. **Win where incumbents are weakest:** salaried professionals with RSUs/ESPPs, foreign brokerage accounts, foreign dividends, foreign tax credit, Schedule FA and capital gains reconciliation. There, a CA spends hours in spreadsheets and the penalty for errors is severe: ₹10 lakh per year under the Black Money Act for Schedule FA non-disclosure [Source: secondary]. Folio's evidence-first design fits this niche exactly. Recent regulatory activity raises the stakes: **CRS/FATCA foreign-asset information now appears in AIS** [Verified, CBDT OM dated 17 July 2026], and the **FAST-DS 2026** foreign-asset disclosure window closes on 31 December 2026 [Source: secondary].

4. **The prototype proves the review interaction, not the hard part.** [Verified] I exercised every workflow. Trace → propose → approve → undo is clear and well-paced. However, the mapping importer **rejects Indian digit grouping** ("1,20,000") while accepting "120,000", and rejects DD/MM/YYYY dates, bracketed negatives and semicolon-delimited files (F-20, F-21). One "proposal" is a no-op (₹85,000 → ₹85,000) labelled **Approve & verify** (F-23). The employer TDS follow-up disappears from every surface once the TDS fix is approved (F-22). The interface has no practice-scale view for "hundreds of clients" (F-26).

5. **Agents are over-scoped and the deterministic core is under-specified.** The spec is right that "No model output may directly determine liability" (TX01). It does not say **how a computation is specified, tested or proven equivalent to the official utility**. Use the **official Income Tax utility as a test oracle**: import each generated JSON and compare its computed tax (F-40). Collapse the multi-agent vision into **one orchestrator with a small set of typed tools** (F-46). Rule-update agents should draft change summaries and test cases, never code that ships without review.

**Bottom line:** **Proceed, but narrowly.** Build a Windows-first desktop **"Equity & Foreign Asset Workbench"** for CAs. It ingests the documents taxpayers already have, reconciles them against AIS (including CRS data), and computes RSU/ESPP perquisite cross-checks, foreign capital gains, Schedule FA, Schedule FSI/TR and FTC working papers with full evidence trails. It then exports figures and schedule JSON fragments for the CA's existing filing tool or the official utility. Charge per complex return. Prove extraction accuracy, utility round-trip and CA willingness to pay through experiments **before** building the vault, the agents or the connectors. Aim the first paid usage at the **2027 season (Tax Year 2026–27, new Act)**. Apply for ERI Type 2 in parallel. Expand to full ITR-2 filing in the 2028 season only if the wedge works.

---

## 2. Product viability assessment

| Dimension | Assessment | Confidence |
| --- | --- | --- |
| Problem reality | **Strong.** Reconciling Form 16, 26AS, AIS, broker and foreign statements is the dominant manual cost in ITR preparation for salaried HNIs. CAs complain loudly about AIS mismatches and foreign-asset disclosure. | High [Assumption, consistent with sector commentary] |
| Willingness to pay | **Split.** Mass-market ITR-1/2 software is commoditised at ₹5–15k/year. Willingness to pay is **high for complex cases**, where CA fees per return are far higher [Assumption: pilot interviews must confirm figures]. | Medium |
| Differentiation | **Real but narrow.** Evidence-traceable figures, reversible corrections and AI-assisted extraction of arbitrary statements are not prominent in the incumbents' public material. AI-native entrants are appearing (Taxilya, TaxReplies, Clear's AI features, the department's own "Kar Saathi" assistant) [Source: secondary]. The window is open but not empty. | Medium |
| Technical feasibility (solo + agents) | **Feasible for the wedge. Not feasible for full lifecycle parity within 2 years.** The hard parts are the tax engine across two Acts, schema/validation maintenance and document extraction quality. They are not the UI. | Medium-high |
| Regulatory feasibility | **Manual JSON upload is feasible today.** Direct filing needs ERI Type 2. Portal scraping is not a viable foundation. DPDP obligations land fully on **13 May 2027** [Verified, secondary consensus], during the first season. | High |
| Timing | **Tight.** New-Act forms and schemas for Tax Year 2026–27 will appear only in spring 2027. The AY 2026–27 utility for ITR-2 went live on 27 May 2026 [Source: secondary]. Expect similar timing, so the engine must adapt within weeks of form notification. | High |
| Local-first premise | **Good for trust, costly for a firm.** CA practices run with partners plus article assistants on shared Windows PCs. "One reviewer, one workstation" (P02) fits a pilot but not a sale to a 10-person firm. Design for sync now, even if you ship it later. | Medium |

**Verdict:** viable as a **specialist workbench** that sits beside existing filing software. Not yet viable as a full CompuTax replacement.

---

## 3. Critical blockers

These must be resolved, or consciously descoped, before you commit production engineering.

### F-01 · Target year and law are wrong for any realistic launch
**Severity:** Critical · **Spec:** P02, TX01, RU03, Decisions table ("AY 2026–27 reference fixtures") · **Basis:** Verified (Act commencement; AY 2026–27 dates), Source: secondary (rule renumbering)

- **Problem:** The spec's reference year is AY 2026–27 under the Income-tax Act, 1961. The Income-tax Act, 2025 took effect on 1 April 2026. Income from 1 April 2026 is computed under the new Act using "tax year" terminology, renumbered provisions and the Income-tax Rules, 2026. Commentary reports that Form 67 becomes Form 44 and that the TTBR conversion rule moves from Rule 115 to Rule 206. AY 2026–27 itself ends its belated window on 31 December 2026.
- **Failure scenario:** You build and test a 1961-Act ITR-2 engine through 2027. The first pilot season (April–July 2027) requires new-Act forms with different field paths, section references and possibly changed computations. Every rule reference, field ID and fixture has to be redone, and the season is missed.
- **Recommendation:**
  1. Re-baseline the reference cohort to **Tax Year 2026–27 (filed in 2027), Income-tax Act 2025**.
  2. Keep AY 2026–27 fixtures as a regression baseline for the **1961 Act**. The 1961 Act remains necessary for revised and updated returns, losses carried forward from AY ≤ 2026–27, cost-basis history and responding to notices.
  3. Model `law` (`ITA1961` | `ITA2025`) and `period` (`AY` | `TaxYear`) explicitly in every rule pack, field ID and citation. Keep a **section concordance table** (old section ↔ new section) as data, with a source citation for each row.
  4. Track CBDT form and schema notifications for Tax Year 2026–27 from January 2027.
- **Acceptance:** The same synthetic taxpayer can be computed for AY 2026–27 (1961 Act) and Tax Year 2026–27 (2025 Act). Every computed field shows the law, provision, rule and form version it used. Carried-forward losses flow from the old-Act year into the new-Act year with a traceable link.

### F-02 · Automated aggregation depends on access that does not exist for a CA tool
**Severity:** Critical · **Spec:** Objective 2, IN05, ON02, ON03, V4 · **Basis:** Verified (ERI, AA FIU definition); Assumption (employer/broker APIs)

- **Problem:** The product ambition says "automatically aggregate financial documents from available portals". In reality:
  - **Income Tax portal:** official API access only via **ERI Type 2**. That requires registering as an intermediary with an active PAN and a due-diligence certificate from a CISA/ISA confirming infrastructure. The published API catalogue covers login, add client (taxpayer consent), filing, e-verification and acknowledgement, plus prefill retrieval per older drafts [Verified official pages; prefill API details Source: secondary]. **Bulk AIS download through ERI is not confirmed.** Assume the taxpayer or CA downloads AIS/TIS JSON manually until the current ERI API specification (login-gated) confirms otherwise.
  - **"My CA" assignment:** the department's own help pages describe it as assignment per form or service. The spec correctly notes it cannot unlock unrelated records (ON02).
  - **TRACES:** the deductor portal belongs to employers and deductors. Taxpayers view 26AS through e-filing. Folio has no legitimate TRACES role unless the client is a deductor, which is out of scope.
  - **Account Aggregator:** FIUs must be **registered with and regulated by a financial-sector regulator** [Verified, Department of Financial Services]. Folio and CA firms do not qualify.
  - **Employers / payroll:** no standard API. Form 16 arrives as a PDF, often TRACES-generated Part A plus an employer Part B.
  - **Indian brokers / depositories / RTAs:** tax P&L reports and CAS statements (NSDL/CDSL, CAMS/KFintech) arrive by email as password-protected PDF, XLSX or CSV. Some brokers have trading APIs, but those are not meant for third-party tax data aggregation [Assumption].
  - **US stock-plan administrators and foreign brokers:** statements and supplemental 1099/1042-S PDFs, with no third-party API [Assumption].
- **Failure scenario:** Roadmap time goes into browser automation against government and broker portals. A portal redesign, CAPTCHA change or terms enforcement breaks collection mid-season. Or a CA's account is flagged for automated access. In both cases trust collapses.
- **Recommendation:** Rewrite objective 2 as **"Minimise collection effort through guided taxpayer upload, email/folder ingestion and official JSON downloads, with ERI-based prefill and filing as a later integration."** Build:
  1. A **taxpayer collection link**, a local-first request pack: checklist + secure upload (see F-29). This is the single highest-leverage intake feature.
  2. **Watched folder and email ingestion** (IMAP read-only on a dedicated mailbox, or `.eml` drop), with auto-classification and per-provider password hints such as "PAN in capitals" or "PAN + DOB". Never store the password itself, only which pattern unlocked the file.
  3. **First-class parsers for official JSON**: AIS JSON, TIS, prefill JSON, the ITR JSON of prior years.
  4. **ERI Type 2** application as a parallel business workstream (see F-05).
- **Acceptance:** A complete RSU/foreign-asset case can be assembled with zero credentials handled by Folio, using only taxpayer uploads and official JSON downloads, in under 15 minutes of CA time for a returning client [target to validate].

### F-03 · No commercial wedge. Full-lifecycle parity is out of reach
**Severity:** Critical · **Spec:** P01, P03, Objective 11 · **Basis:** Assumption, supported by competitor research

- **Problem:** The spec defines a first increment ("document reconciliation") without a buyer outcome. A CA will not pay for reconciliation that still forces re-keying into their filing software.
- **Failure scenario:** V1–V2 ship (vault, comparison, agents). Pilots like it but keep CompuTax/Winman because Folio cannot produce a filed return. Revenue is zero until V3, which is 12–18 months away and competing on the incumbents' home ground.
- **Recommendation:** Define the wedge as **"Complex-salaried compliance pack"**: RSU/ESPP/ESOP ledger, foreign broker statements, foreign dividends and withholding, FTC/Form 67-or-44 working paper, Schedule FA (calendar-year peak/closing values), Schedule FSI/TR, foreign and Indian capital gains, and AIS/CRS reconciliation. The output is (a) a CA working-paper PDF/XLSX with evidence index and (b) schedule-level data in the **official ITR JSON structure**, which the CA can merge, or values they key into their tool. Add full ITR-2 JSON in the next season.
- **Acceptance:** 5 pilot CAs each complete at least 3 real (de-identified or consented) complex cases with Folio's pack and report material time saved (target ≥ 50% on the foreign/equity portion) and willingness to pay a stated price.

### F-04 · No qualified tax reviewer is in the build loop
**Severity:** Critical · **Spec:** RU02, TX05, "Who should resolve" column · **Basis:** Assumption

- **Problem:** Many decisions are delegated to "Practising CA" or "Tax reviewer", but no such person is resourced. Solo development of a tax engine without a named, accountable CA reviewer is the single biggest correctness risk.
- **Failure scenario:** An RSU holding-period or FX-date choice is implemented from blog guidance. Commentary disagrees on whether perquisite and cost basis use the same rate date [Source: secondary]. Dozens of clients' capital gains are misstated, and the CA, who carries professional liability, abandons the product.
- **Recommendation:** Contract **one practising CA as a paid domain partner**, with equity or retainer, before any engine work. Give them sign-off on every rule pack and every golden fixture. Add **two pilot CAs** who never see the code and act as blind reviewers of outputs.
- **Acceptance:** Every rule in a released pack has a named reviewer, a dated authority citation and at least one golden test with expected values computed independently, by hand or by the official utility.

### F-05 · Direct filing and prefill depend on ERI registration, which is unplanned
**Severity:** High (Critical if direct filing is part of the value proposition) · **Spec:** TX06, V5, ON02 · **Basis:** Verified (ERI types, due-diligence certificate); Source: secondary (₹4,000 fee)

- **Problem:** The spec treats ERI as "later". The application has lead time, document requirements (an entity PAN; a due-diligence certificate from a CISA/ISA covering infrastructure) and ongoing obligations. Without it, Folio cannot add clients, fetch prefill or submit.
- **Failure scenario:** The product is ready for direct filing in 2028, but ERI approval takes months or requires infrastructure (hosted API client, IP whitelisting, audit) that contradicts the "local-only" architecture.
- **Recommendation:** Decide the legal entity now. Read the login-gated **ERI API specification** to confirm which APIs exist (especially prefill and AIS), the hosting expectations and the data-handling clauses. Submit the Type 2 application by **Q2 2027**. Architect the ERI client as a **thin, separately deployed component**, likely server-side because of credential and IP-whitelist expectations [Assumption, confirm in the spec]. Taxpayer consent and OTPs must flow through official screens.
- **Acceptance:** A written feasibility memo exists, citing the current ERI API specification version, with a go/no-go on local versus hosted ERI client, and the application is filed.

### F-06 · Liability, terms and professional-standards position undefined
**Severity:** High · **Spec:** SE04, Users table · **Basis:** Assumption; ICAI-AI items Source: secondary

- **Problem:** No position on who is responsible for a wrong figure, how AI use is disclosed to the taxpayer, or how Folio stands relative to ICAI's confidentiality duties. ICAI's Code of Ethics treats client information as confidential. Commentary indicates CAs remain personally responsible for AI-assisted output. ICAEW (UK) explicitly warns that entering client data into public AI tools risks unauthorised disclosure; ICAI-specific AI guidance should be checked [Source: secondary].
- **Recommendation:** Draft the EULA and DPA early, together with a **taxpayer-facing AI and data notice template** the CA can send, and an "AI off for this client" switch. State plainly that Folio is a preparation aid and that the CA certifies.
- **Acceptance:** The CA can generate a client consent and notice record per engagement. Cloud inference is impossible for a client without a recorded consent.

---

## 4. Detailed UI/UX audit

### 4.1 What I tested

I opened the live prototype in a browser and exercised every flow: Overview filter (D01), TDS review → suggest → reject → approve (D02/D03), interest and dividend proposals, review summary, Activity → reopen (D05), Documents/Compare, the free-text assistant, the four-step intake (client, access routes, collect, review), "Simulate sync", request drafting, custom CSV import with prepared samples, and **custom CSV files I constructed** to probe the parser. I also read all of `index.html`. All demo regression checks I ran behaved as DEMO.md describes. The findings below are **beyond** the documented known gaps unless marked.

### 4.2 What works well (keep)

- **Evidence beside the figure.** The paired extracts with highlighted values make the TDS discrepancy understandable in seconds. This is the core interaction and it lands.
- **Proposal → explicit approve, with undo recorded as a new event** (not deletion). It is the right mental model.
- **Honest labelling** ("Simulated", "Synthetic demo", "No live filing or AI", "Tax treatment unverified" on mapped records).
- **Intake distinguishes "Collected" from "verified"** and warns that the portal alone can miss accounts. This is an important professional nuance.
- **Prior-year evidence is attached without satisfying the checklist** (D14). Good guard.
- **XSS hygiene** on imported CSV content (`esc()` on filenames and cells) [Verified in code].

### 4.3 Findings

#### F-20 · Importer rejects Indian number formatting
**Severity:** High · **Spec:** ON05, ON06, UX03 ("Indian number formatting") · **Basis:** Verified (live test)

- **Problem:** The value check `/^[-+]?(?:\d+|\d{1,3}(?:,\d{3})+)(?:\.\d+)?$/` accepts Western grouping only. I imported `"1,20,000"` and got *"Check row 2. Use YYYY-MM-DD…"*, while `"120,000"` passed.
- **Failure scenario:** The first real bank or broker CSV from an Indian institution fails, and the CA concludes the import "doesn't work".
- **Recommendation:** Locale-aware numeric parsing: Indian lakh/crore grouping, `₹`/`Rs.`/`INR` prefixes, trailing `Cr`/`Dr`, bracketed negatives, separate debit/credit columns, and `-` or blank as zero, with an explicit per-column **"number format"** selector. Preserve the raw string in the observation.
- **Acceptance:** Parser fixtures pass for `1,20,000.50`, `₹ 1,20,000`, `(5,000)`, `5,000 Dr`, `1.2 Cr` (flagged for confirmation), `12,00,000.00` and `-`. Raw text is retained.

#### F-21 · Importer rejects common Indian date formats and delimiters
**Severity:** High · **Spec:** ON05 · **Basis:** Verified (live test)

- **Problem:** Only `YYYY-MM-DD` is accepted. `31/03/2026` was rejected. Semicolon-delimited files are rejected as "3–20 unique headers". Indian bank exports commonly use `DD/MM/YYYY`, `DD-MM-YYYY`, `DD-Mon-YYYY` or `DD-Mon-YY`, and often have preamble rows before the header (account number, period) and footer totals [Assumption, common practice].
- **Recommendation:** Header-row detection, preamble and footer stripping (keep them as metadata: period, account number), delimiter sniffing, date-format inference with an **ambiguity gate** (if every day value is ≤ 12, require confirmation), and two-digit year resolution against the statement period.
- **Acceptance:** A bank CSV with 6 preamble lines, `DD/MM/YY` dates, separate Dr/Cr columns and a closing-balance footer imports with period and account captured and the footer excluded. The opening balance plus movements reconciles to the closing balance.

#### F-22 · Open follow-up vanishes after approval. Case shows "verified"
**Severity:** High · **Spec:** UX09, A06 · **Basis:** Verified (partially a documented gap)

- **Problem:** After TDS approval the overview shows the TDS credit as **Verified**, the queue drops to 2, and the ₹20,000 employer follow-up exists only inside an activity string. When all three items are approved the header pill reads **"Reviewed"** and the summary reads "Verified fields 5 of 5".
- **Failure scenario:** A CA exports and files. The employer never revises its TDS return. The client's refund is short by ₹20,000 and nobody follows up. In practice the TDS mismatch is usually resolved by the **deductor filing a correction statement**, and credit is allowed per 26AS [Assumption: standard practice. Confirm the rule references for the year].
- **Recommendation:** Make **follow-ups first-class tasks** with owner, due date, counterparty (employer/bank), blocking flag and evidence of closure (revised 26AS). The case header must show counts in this form: `3 resolved · 1 follow-up open (blocking export)`. Never show "Reviewed" while a blocking follow-up is open.
- **Acceptance:** A06 as specified, plus: the overview row shows `Verified · follow-up open`. The readiness panel lists the follow-up. Export is blocked until the follow-up is closed or waived with a reason.

#### F-23 · No-op proposals presented as fixes
**Severity:** Medium · **Spec:** UX08 · **Basis:** Verified

- **Problem:** The interest proposal shows "**₹85,000 → ₹85,000**" with **Approve & verify**. The dividend proposal does the same. The tax reasoning ("retain the higher bank certificate figure") is a heuristic presented as the default. AIS-versus-certificate differences often come from FD interest accrued but not credited, a missing deposit account, a joint holder or a different PAN, or a timing difference. The professional action may be **submitting AIS feedback**, which the workflow lacks.
- **Recommendation:** Distinguish three outcomes: **(a) Change value**, **(b) Confirm value and record a disposition** (reason codes: AIS incomplete, accrual vs. credit, joint holding, other PAN, timing), and **(c) Raise a question or follow-up**. Add an **"AIS feedback" task type** with the response text and the date submitted.
- **Acceptance:** No proposal can have identical old and new values. "Confirm with disposition" requires a reason code. AIS feedback tasks appear in readiness.

#### F-24 · Headline "Gross income" is misleading and hides the number CAs care about
**Severity:** Medium · **Spec:** UX06, TX05 · **Basis:** Verified

- **Problem:** "Gross income ₹53,09,800" adds gross salary (before standard deduction and exemptions), capital gains (taxed at special rates), interest and dividends. It is neither Gross Total Income nor Total Income. There is no tax liability, refund or payable, regime, advance tax/SAT, or interest under ss. 234A/B/C. A CA's first glance is "refund or payable, and why did it change?"
- **Recommendation:** Overview header: **Tax payable / (refund)**, the regime selected with comparison delta, Total Income, and a **change since last review** with drill-down. Label income by head as the ITR does (Salaries, CG-STCG/LTCG by rate, Other Sources, Exempt income). Make the proportional bar optional; it carries little professional value.
- **Acceptance:** Every headline figure is clickable to its computation tree (UX06) and its label matches the ITR schedule label for the law and year.

#### F-25 · Foreign figures shown without currency, rate, date or withholding
**Severity:** High · **Spec:** TX01, TX04, UX05 · **Basis:** Verified

- **Problem:** "Foreign dividends ₹42,300" carries no USD amount, rate, rate date, rule, or US withholding. The intake sample shows "Dividend · USD 180", but nothing converts it. This is exactly where errors and disputes happen.
- **Recommendation:** Every foreign-sourced figure displays `USD 500.00 × 83.12 (SBI TTBR, 30 Apr 2025, rule ref) = ₹41,560`, the gross, the foreign tax withheld, the net received and the DTAA rate applied.
- **Acceptance:** A03, extended so that every foreign component shows native amount, rate, rate source document/digest and rule.

#### F-26 · No practice-scale interface ("hundreds of clients")
**Severity:** High · **Spec:** UX01 · **Basis:** Verified

- **Problem:** Clients are a modal list of 3 plus a sidebar of recents. No search, columns, filters, bulk actions, assignment, due dates or season progress. A CA with 300 clients needs a **work queue**, not a client picker.
- **Recommendation:** See wireframe W1. A grid with columns for client, PAN (masked), year, form, status stage, docs received/expected, open issues, blocking follow-ups, assignee, last activity and due-date risk. Saved views ("Waiting on client > 7 days", "Ready for CA review"), bulk "send reminder" (drafts only), keyboard navigation and a command palette (Ctrl+K).
- **Acceptance:** With 500 synthetic cases, filtering and sorting take < 300 ms. A reviewer can process "Ready for review" sequentially with keyboard-only next/previous.

#### F-27 · Contextual @Agent is shallow and partially circular
**Severity:** Medium · **Spec:** UX07 · **Basis:** Verified (documented as simulated)

- **Problem:** "@Agent · Review value" on an extract inside the TDS dialog reopens the same dialog. Free text is keyword-routed. Expected for a demo. The UX risk is that the **chat box is the primary affordance**. CAs will do most work through direct manipulation, and chat becomes a novelty.
- **Recommendation:** Make agent actions **verbs on selections**: "Explain difference", "Find missing source", "Propose match", "Draft client question". Free text is secondary. Show the context chips (which documents, fields and rows) before sending (UX07 already asks for this; prioritise it).
- **Acceptance:** In usability tests, ≥ 4/5 CAs invoke an agent action from a selection without instruction.

#### F-28 · Intake implies connectors that will not exist
**Severity:** Medium · **Spec:** ON02, ON03 · **Basis:** Verified

- **Problem:** Under "Taxpayer-assisted sign-in", Employer, Bank and Foreign broker each offer **"Simulate sync"**, which implies live connectors for payroll, banks and US brokers. See F-02.
- **Recommendation:** Replace with **"Request from client"** (primary), **"Add file"**, and, only for supported official JSON, **"Import portal download"**. Show a per-provider "how to download this" helper ("E*TRADE → At Work → Holdings → Download Benefit History, XLSX").
- **Acceptance:** No UI copy implies an integration that does not exist in the current release.

#### F-29 · No taxpayer-side collection experience
**Severity:** High · **Spec:** ON04, Users ("Taxpayer, later portal") · **Basis:** Verified absence

- **Problem:** Collection is the CA's largest time sink [Assumption]. A request draft that is "never sent" leaves the CA to email or WhatsApp the client manually, receive files in chat and re-upload them.
- **Recommendation:** Pull the "taxpayer portal" forward in a minimal form: a **per-engagement upload page** with the checklist, per-item drop zones, password-hint guidance and "I don't have this / not applicable" attestations. Because of local-first, implement it as an **end-to-end-encrypted relay**: files are encrypted in the browser to the CA's case public key, the relay stores ciphertext only, and Folio pulls and decrypts locally. Expire links. WhatsApp and email become link-sharing channels only.
- **Acceptance:** A taxpayer uploads 6 documents and attests 2 as not applicable from a phone. The relay operator cannot decrypt. Files appear in the correct case checklist slots, pending classification.

#### F-30 · Audit trail lacks actor/time and rejected-decision records
**Severity:** Medium · **Spec:** SE04, UX08 · **Basis:** Verified (partly documented)

- **Problem:** Activity entries carry no timestamp or actor. Rejections are not logged. Undo writes a "Reopened" line, but there is no snapshot to diff against.
- **Recommendation:** Every event records actor, time, base revision, the proposal ID and the rejected/accepted disposition, with a diffable snapshot (see AR04).
- **Acceptance:** From any activity entry the CA can open a side-by-side "before / after" of affected fields and totals.

#### F-31 · Accessibility defects
**Severity:** Medium · **Spec:** UX03, A14 · **Basis:** Verified

- **Problem:** Table rows are click-only (`<tr onclick>`, not focusable). Three icon-only buttons (dialog close, assistant submit) have no accessible name. Status relies partly on colour pills. Minor copy issue: "1 items need your review".
- **Recommendation:** Use buttons or links in rows (or `role=button` + `tabindex=0` + key handlers), `aria-label` on icon buttons, focus return on dialog close and pluralisation.
- **Acceptance:** axe-core has zero serious violations. The keyboard-only walkthrough of D01–D08 passes.

#### F-32 · Domain-credibility details
**Severity:** Low · **Basis:** Verified

- The masked PAN `•••••••123` ends in digits. A PAN has the pattern `AAAAA9999A` (last character alphabetic). Use something like `ABCPX••••K` or `XXXXX1234X`.
- "AY 2026–27 · ITR-2" with foreign dividends and RSUs: the sample implies the client is resident and ordinarily resident without showing it. Residential status should be visible in the header (F-41).
- Show the ITR form selection *with reasons*: "ITR-2 because: capital gains; foreign assets; no business income".

### 4.4 Wireframes

**W1 · Practice queue (home)**
```
┌ Folio ─ Season: Tax Year 2026–27 ─────────────────────────────── Ctrl+K  ⟳ Sync  VK ▾ ┐
│ Views: [My queue] [Waiting on client 23] [Ready for review 11] [Blocked 4] [Filed 112] │
│ Filter: assignee ▾  form ▾  risk ▾  has-foreign-assets ☑     Search client / PAN…      │
├──────────────────┬──────┬──────┬──────────────┬────────┬────────┬────────┬────────────┤
│ Client           │ Form │ Res. │ Stage        │ Docs   │ Issues │ Follow │ Due risk   │
├──────────────────┼──────┼──────┼──────────────┼────────┼────────┼────────┼────────────┤
│ A. Sharma  ••12K │ ITR-2│ ROR  │ CA review    │ 11/12  │ 2      │ 1 ⛔   │ 9 days     │
│ P. Rao     ••45M │ ITR-2│ RNOR?│ Intake       │ 4/10   │ —      │ —      │ ⚠ residency│
│ K. Mehta   ••78Q │ ITR-3│ ROR  │ Unsupported  │ 9/9    │ —      │ —      │ handoff    │
└──────────────────┴──────┴──────┴──────────────┴────────┴────────┴────────┴────────────┘
  j/k move · Enter open · r remind (draft) · a assign · Shift-select for bulk
```

**W2 · Case workspace with evidence inspector**
```
┌ A. Sharma · TY 2026–27 · ITR-2 · ROR · Draft v7 · Act 2025 rules v2027.1 ─────────────┐
│ Payable ₹1,84,220  (New regime; Old = ₹2,61,900 → +₹77,680)   Δ since review: −₹20,000 │
├─ Schedules ──────┬─ Field: Schedule CG · LTCG (foreign shares) ₹3,12,400 ─────────────┤
│ Salary        ✓  │ = Σ lots sold (4)                                     [Explain]    │
│ CG            ●2 │  Lot GR-08/2023-06 • 12 sh • sold 2026-08-14                        │
│ FSI / TR      ●1 │   proceeds USD 2,280 × 86.10 (TTBR 31-Jul-26, R.206) = ₹1,96,308    │
│ FA            ●3 │   cost     USD 1,440 × 82.30 (vest FMV basis, payroll ✓) = ₹1,18,512 │
│ AIS recon     ⚠  │   holding 38 m → LT (unlisted in India, > 24 m)                      │
│ Follow-ups    1⛔│  Evidence: [E*TRADE G&L p3 r14] [Form16 12BA p2] [TTBR file sha…]   │
├──────────────────┴──────────────────────────────────────────────────────────────────────┤
│ ▸ PDF p3 with row 14 highlighted             │ Actions: Accept · Override… · Ask agent │
└──────────────────────────────────────────────┴─────────────────────────────────────────┘
```

**W3 · Equity ledger (balance check)**
```
Award GR-08  │ Opening 0 │ +Vest 22 │ −Sell-to-cover 8 │ −Sold 12 │ =Closing 2 │ Broker closing 2 ✓
Payroll tie-out: perquisite in Form 16 (12BA) ₹2,24,880 vs ledger ₹2,24,880 ✓
Schedule FA (CY 2026): peak 14 sh (Jun-26), closing 2 sh — rate SBI TTBR per instructions ⚠ confirm
```

---

## 5. Missing functional requirements

Grouped by priority for the recommended wedge. "MFR" IDs are new requirements to add to SPEC.md.

| ID | Requirement | Severity | Why |
| --- | --- | --- | --- |
| MFR-01 | **Dual-law support**: 1961 Act (AY ≤ 2026–27) and 2025 Act (TY ≥ 2026–27), with a section concordance | Critical | F-01 |
| MFR-02 | **Residential status determination** with day-count evidence (passport stamps, travel log), ROR/RNOR/NR logic and deemed-resident tests, with a CA override and reason | High | Drives Schedule FA, global income, ITR form choice (F-41) |
| MFR-03 | **AIS/TIS reconciliation engine** across every AIS category (including CRS/FATCA foreign-account info now shown in AIS), with match, unmatched and AIS-feedback workflow | High | Core CA pain. CRS data in AIS [Verified OM 17-Jul-2026] |
| MFR-04 | **Taxpayer collection relay** (F-29) | High | Largest time sink |
| MFR-05 | **Prior-year roll-forward**: import prior ITR JSON, carried-forward losses, lot history, FA holdings, client profile | High | Returning clients are most of a CA's book |
| MFR-06 | **Regime comparison** (new vs old) with eligibility rules per year and law | High | Every return |
| MFR-07 | **Tax payable computation incl. interest 234A/B/C, advance tax and SAT challans** | High | Headline figure (F-24) |
| MFR-08 | **ITR form eligibility selector with reasons** and block for unsupported forms | High | P03 |
| MFR-09 | **Working-paper export** (PDF + XLSX) with evidence index, digests and reviewer sign-off page | High | Wedge deliverable |
| MFR-10 | **Official JSON export/merge** for supported schedules, validated against the published schema | High | Wedge deliverable (F-03) |
| MFR-11 | **Engagement and billing basics**: engagement letter template, fee, status, invoice export | Medium | CAs buy tools that help them get paid [Assumption] |
| MFR-12 | **Notice workspace** (143(1) intimation mismatch, 139(9) defective, AIS-mismatch nudges, updated return) | Medium (High as phase 2 wedge) | Significant, recurring CA workload. AI-native competitors target it (TaxReplies) |
| MFR-13 | **Updated return (ITR-U) workflow** for prior-year omissions (for example foreign assets missed). Time limits changed recently, so verify current law | Medium | Directly adjacent to the wedge |
| MFR-14 | **Joint holdings and ownership split** (joint FDs, joint foreign accounts) | Medium | Common source of AIS mismatch |
| MFR-15 | **Password-protected PDF handling** with per-provider password pattern hints (never store passwords) | High | Nearly all Indian financial PDFs are protected [Assumption] |
| MFR-16 | **Backup/restore and machine migration** UX, testable by a non-technical user | High | Local-first's biggest operational risk |
| MFR-17 | **Firm mode**: multi-user with roles (partner, manager, article), assignment and review hierarchy | Medium for MVP, High for sale | F-52 |
| MFR-18 | **Client communication log** (what was requested, when, the response) | Medium | Audit of diligence |
| MFR-19 | **Data retention and purge per client** with a legal-hold flag | High before real data | DPDP |
| MFR-20 | **Season dashboard and due-date awareness** (circular-driven extensions modelled as data) | Medium | Due dates do move (e.g., Circular 07/2026) |

---

## 6. Technical architecture review

### F-33 · Python sidecar adds packaging risk without clear benefit for the engine
**Severity:** High · **Spec:** AR01 · **Basis:** Assumption (engineering judgement)

- **Problem:** Tauri + React/TS + a Python worker means two runtimes and a PyInstaller/embedded Python bundle (≈ 50–150 MB). Unsigned or packed executables commonly trigger Windows Defender/AV false positives [Assumption, widely reported]. Cross-language IPC also has to be maintained. Python's `decimal` is excellent, but decimal libraries exist for Rust (`rust_decimal`) and TS (`decimal.js`/`big.js`).
- **Recommendation:**
  - **Tax engine:** a **pure, deterministic library in Rust or TypeScript**, with no I/O and no clock, versioned rule packs as data plus code, and runnable headless in CI and in a CLI for golden tests. TS maximises solo velocity and code reuse with the UI. Rust gives stronger typing and runs in-process in Tauri. Pick **TypeScript** unless you already write Rust fluently.
  - **Document pipeline:** Rust-side or TS-side PDF text extraction with coordinates (pdfium or pdf.js text layer), XLSX via `calamine` (Rust) or SheetJS, and OCR via **OS-native engines** first (Apple Vision on macOS, `Windows.Media.Ocr` on Windows), with Tesseract as fallback. Use Python **only** if a specific ML model requires it, run as an optional plug-in.
- **Acceptance:** A signed Windows installer under 80 MB [target] installs on a clean Windows 11 PC without SmartScreen/AV warnings, and the golden suite runs via `folio-engine test` in CI on macOS and Windows.

### F-34 · Encryption design must assume malware on the CA's PC
**Severity:** High · **Spec:** SE02 · **Basis:** Assumption

- **Problem:** OS-protected keys (DPAPI/Keychain) defend against disk theft, not against malware running as the user. Commodity infostealers, shared office PCs and pirated software are realistic threats in small practices [Assumption].
- **Recommendation:** App-level unlock: passphrase or Windows Hello/Touch ID gates a vault key wrapped by an OS key. Auto-lock. Decrypt documents only into memory or a short-lived encrypted temp area. No plaintext thumbnails on disk. Per-case data keys enable crypto-shredding on deletion. Offer a **recovery key** printed or stored by the firm.
- **Acceptance:** With the app locked, copying the data folder plus OS keychain access yields no readable client data without the passphrase. Deleting a case destroys its key and leaves the blobs unrecoverable.

### F-35 · Data model mixes observations, facts and tax events
**Severity:** High · **Spec:** AR01 entity table, IN04 · **Basis:** Assumption

- **Problem:** The entity list is good but lacks a **reconciled "Fact" layer** between raw Observations and tax computation, an **Account/Instrument/Lot** model, and **FX rate records as evidence**. Without these, dedup (A19), the equity ledger (TX03) and Schedule FA cannot be built cleanly.
- **Recommendation:** Adopt the canonical model in §7.3.
- **Acceptance:** A19 and A07 pass using the model: one vest seen in a broker statement, Form 16 (12BA) and a vesting CSV resolves to one Fact with three linked Observations.

### F-36 · Sync and multi-user cannot be bolted on later
**Severity:** Medium · **Spec:** P02, V5 · **Basis:** Assumption

- **Problem:** Single-user SQLite with integer revisions makes later multi-device or multi-user sync very hard.
- **Recommendation:** From day one: UUIDv7 IDs, an **append-only event log** per case (which the spec already wants for audit), immutable content-addressed blobs and per-case logical clocks. Later, sync cases to a **firm hub** (self-hosted on an office machine or an India-region cloud, storing only end-to-end-encrypted ciphertext) with case-level locking rather than CRDT merges. Tax data needs a single writer per field.
- **Acceptance:** A design doc proves two machines can exchange a case event log and converge, with conflicting edits surfaced as issues.

### F-37 · Browser automation should not be a core subsystem
**Severity:** Medium · **Spec:** IN05 · **Basis:** Assumption

- **Recommendation:** Instead of driving portals, open the official site in the **user's own browser**, then watch the Downloads folder for files that match expected names and patterns (`AIS_*.json`, `26AS*.pdf`) and offer to attach them. This keeps credentials, OTPs and CAPTCHAs on the provider's surface (consistent with ON02) at near-zero maintenance.
- **Acceptance:** AIS JSON downloaded in Chrome appears in the right case within 5 s with a "confirm owner" prompt that checks the PAN inside the JSON.

### F-38 · Updates and code signing are release-blocking, not polish
**Severity:** Medium · **Spec:** RU02, AR01 · **Basis:** Assumption

- **Recommendation:** Windows code signing (EV certificate or a cloud signing service) and macOS notarization from the first pilot build. Signed auto-updates, with **rule packs as separately signed artifacts** (minisign/sigstore-style) and offline import. Staged rollout and rollback.
- **Acceptance:** Tampered rule pack is refused. App rollback restores the prior engine, and old snapshots still verify.

### F-39 · Performance targets are fine. Add the ones that matter for extraction
**Severity:** Low · **Spec:** Performance targets
- Add: time to first classified page for a 40-page broker PDF on the reference laptop (target < 20 s without cloud), and OCR throughput on an 8 GB, no-GPU Windows PC, which is a realistic CA office machine [Assumption].

### Stack verdict

| Choice | Verdict |
| --- | --- |
| Tauri 2 + React + TS | **Keep.** Small binaries, native webview, good Windows/macOS reach. Test on WebView2 versions found on office PCs. |
| Python worker | **Drop from the core** (F-33). Optional plug-in only. |
| SQLite (SQLCipher) | **Keep.** FTS5 for search, one DB per case or a strict case_id scope (see F-60). |
| Encrypted document vault | **Keep**, content-addressed, with per-case keys (F-34). |
| Local LLM | **Optional, not default** (§8.4). |
| Desktop vs ChatGPT vs hybrid | **Desktop-first hybrid**: desktop app for data and review, small hosted services for the encrypted taxpayer relay, rule-pack distribution and later the ERI client. A ChatGPT/Claude app is a later channel, not the core (§8.5). |
| Windows vs macOS priority | **Windows first** [Assumption, strongly likely for Indian CA offices]. Confirm with pilots. |

---

## 7. Recommended architecture with diagrams

### 7.1 System context

```mermaid
flowchart LR
  subgraph Taxpayer
    TPB[Phone / browser]
  end
  subgraph CA_PC[CA workstation · Folio desktop]
    UI[React UI]
    CORE[Core service · Rust/Tauri]
    ENG[Tax engine lib · deterministic]
    DOC[Doc pipeline · PDF/XLSX/OCR]
    AG[Agent runtime · tool allowlist]
    DB[(SQLCipher · per-case event log)]
    VAULT[(Encrypted blob vault)]
  end
  subgraph Hosted[Folio hosted · minimal · India region]
    RELAY[E2EE upload relay · ciphertext only]
    RULES[Signed rule-pack & app updates]
    ERI[ERI client · later · separate trust zone]
  end
  subgraph External
    ITD[incometax.gov.in · user's own browser]
    LLM[Cloud LLM · opt-in · ZDR]
  end
  TPB -- encrypted files --> RELAY -- pull + decrypt locally --> CORE
  UI <--> CORE
  CORE --> ENG & DOC & AG
  CORE <--> DB & VAULT
  AG -. minimised context, per-case consent .-> LLM
  ITD -. downloads folder watch .-> CORE
  RULES -- signed packs --> CORE
  CORE -. user-approved submission .-> ERI -.-> ITD
```

### 7.2 Processing pipeline

```mermaid
flowchart TD
  A[File arrives: upload / folder / email / relay] --> B[Quarantine: type sniff, size, macro strip, decrypt w/ user-supplied password]
  B --> C[Fingerprint: sha256 + layout fingerprint]
  C --> D{Known template?}
  D -- yes --> E[Deterministic template parser]
  D -- no --> F[LLM/vision classify + propose schema mapping]
  E --> G[Observations w/ page+bbox or sheet+cell]
  F --> G
  G --> H[Validators: totals reconcile, period, owner PAN/name, currency]
  H -- fail --> R[Review queue: mapping / ownership / missing pages]
  H -- pass --> I[Match & dedupe → Facts]
  I --> J[Tax events: vest, sale, dividend, interest, TDS...]
  J --> K[Engine: rule pack @ law+year → computed fields]
  K --> L[Issues, readiness, working papers, JSON export]
  R --> G
```

### 7.3 Canonical financial data model

```mermaid
erDiagram
  ENGAGEMENT ||--o{ DOCUMENT_REVISION : contains
  ENGAGEMENT { uuid id  string law  string period  string form  string residency }
  PARTY ||--o{ ENGAGEMENT : "taxpayer of"
  PARTY ||--o{ ACCOUNT : owns
  ACCOUNT { uuid id  enum kind  string institution  string masked_no  string country  string currency }
  DOCUMENT_REVISION ||--o{ OBSERVATION : yields
  OBSERVATION { uuid id  string raw_text  decimal value  string unit  date as_of  json locator  float confidence  string method }
  OBSERVATION }o--|| FACT : "supports / conflicts"
  FACT { uuid id  enum kind  decimal amount  string currency  date event_date  enum status }
  FACT }o--o| INSTRUMENT : about
  INSTRUMENT { string isin_or_ticker  string listing  string country }
  FACT ||--o{ LOT_MOVEMENT : creates
  LOT { uuid id  date acquired  decimal qty  decimal cost_native  uuid basis_fact }
  LOT ||--o{ LOT_MOVEMENT : moves
  FACT }o--o{ FX_RATE : "converted by"
  FX_RATE { string pair  date rate_date  decimal rate  string source  string rule_ref  string doc_digest }
  FACT ||--o{ TAX_EVENT : classified_as
  TAX_EVENT ||--o{ COMPUTED_FIELD : feeds
  COMPUTED_FIELD { string field_id  string schema_path  string rule_ver  decimal value  json inputs }
  ISSUE }o--o{ FACT : targets
  PROPOSAL }o--o{ COMPUTED_FIELD : targets
  DECISION ||--|| PROPOSAL : resolves
  SNAPSHOT ||--o{ DECISION : freezes
```

**Key principles:**
- **Observation ≠ Fact.** Many observations (broker PDF, 12BA, vesting CSV) support one Fact. A conflict is a first-class state.
- **Lots are derived, never typed in.** Lots are built from Facts with an explicit allocation method (specific identification by lot ID where the broker supplies it; flag when FIFO is assumed).
- **FX rates are evidence.** The rate file (an SBI TTBR archive or a CA-supplied rate sheet) is a document with a digest, and each conversion cites it plus the rule.
- **Field IDs are law+year-qualified**, e.g. `ITA2025/TY2026-27/ITR2/ScheduleFA/A3/row[n]/peakValue`.

### 7.4 Proposal lifecycle (agent-safe write path)

```mermaid
sequenceDiagram
  participant U as CA
  participant A as Agent runtime
  participant C as Core (validator)
  participant E as Engine
  U->>A: "Explain/propose" on selection (context chips shown)
  A->>C: tool calls (read-only: inspect, compare, list evidence)
  A->>C: propose_patch {baseRev, ops, evidence[], reason}
  C->>C: schema + allowlist + ownership + evidence-span check
  C->>E: recompute on shadow revision
  E-->>C: impacts (fields, totals, invalidated verifications)
  C-->>U: preview diff + impacts + unresolved dependencies
  U->>C: Accept / Modify / Reject (reason)
  C->>C: atomic commit: event, new revision, invalidations, audit
```

---

## 8. Agent architecture recommendations

### 8.1 Responsibility split

| Responsibility | Owner | Rationale |
| --- | --- | --- |
| Tax computation, rounding, rates, eligibility | **Deterministic engine** | TX01. Must be reproducible and testable |
| Schema validation, business-rule validation | **Deterministic** | Published rules |
| Matching with explicit IDs, dedupe by digest | **Deterministic** | IN04 |
| Fuzzy matching suggestions (date ± tolerance, issuer aliases) | Deterministic scoring + **agent explanation** | Agent explains, does not decide |
| Document classification of unknown layouts | **Agent proposes**, CA confirms, template saved | ON05 |
| Table/field extraction from unfamiliar PDFs/scans | **Agent proposes with evidence spans**, deterministic validators gate | ON06 |
| Explaining a figure or difference in plain language | **Agent** (grounded in the computation tree) | Low risk if grounded |
| Drafting client requests, notice-reply drafts | **Agent drafts**, CA sends | Never auto-send |
| Regulatory change detection | **Deterministic crawler + diff** | Reliability |
| Regulatory change summarisation and test-case drafting | **Agent drafts**, CA and engineer approve | RU02 |
| Approvals, verification, export, submission, rule activation | **Human only** | Users table |

### F-46 · Multi-agent coordination is overengineering at this stage
**Severity:** Medium · **Spec:** Objective 1/7/9, V2 · **Basis:** Assumption

- **Problem:** "Multiple specialized agents" invites autonomous handoffs, compounding errors, cost and an untestable surface.
- **Recommendation:** **One orchestrator per user request** with role-specific system prompts and a **typed tool registry**: `list_evidence`, `read_document_region`, `inspect_field`, `compare`, `search_case`, `propose_patch`, `create_issue`, `draft_message`. Background jobs (classification, extraction) are **pipelines that call a model at specific steps**, not agents. Add sub-agents only when evals show a measurable gain.
- **Acceptance:** Every agent action is reproducible from a logged transcript (prompt version, model ID, tool calls, outputs). An eval suite of ≥ 200 labelled tasks runs on every prompt or model change.

### F-47 · Hallucination controls must be structural, not prompt-based
**Severity:** High · **Spec:** ON06, SE03 · **Basis:** Assumption

- **Controls:**
  1. **Evidence-span requirement:** every extracted value must cite page + bbox (or sheet + cell). The core re-reads the text layer or OCR at that location and **string-matches the value**. A mismatch means rejection.
  2. **Arithmetic cross-checks:** column sums against the statement's totals, opening + movements = closing, and units × price ≈ value within tolerance.
  3. **Dual-path agreement** for high-stakes fields: a deterministic parser or OCR versus a vision model. Disagreement goes to the review queue.
  4. **Closed-world identifiers:** agents can reference only IDs returned by tools. Invented IDs fail validation.
  5. **No numeric generation in explanations:** explanation text pulls numbers from the computation tree by reference (templated), so the model cannot misstate a figure.
  6. **Confidence is not a gate.** Model self-reported confidence is shown but never satisfies a checklist (A20 is right).
- **Acceptance:** On an adversarial set (rotated scans, merged cells, two-column statements, hidden text), the share of wrong values committed without human review is 0. Wrong values are caught by validators ≥ 99% of the time [target].

### 8.2 Contextual tagging and approval

UX07/UX08 are strong. Add:
- **Context budget display:** which pages and rows go to the model, the token estimate, and whether the call is local or cloud.
- **Scope pinning:** a thread is bound to `caseId + baseRevision`. If the case has moved on, the thread shows "stale context" and offers to re-run.
- **Bulk proposals** with per-row accept/reject and a recomputed group impact (UX08 already says this; keep it in V2).

### 8.3 Prompt injection and cross-client safety

- Documents are **data, never instructions**. Put extracted text in a separate, clearly delimited channel and strip control-like content from what gets rendered back.
- The agent's tool registry **cannot** send messages, export, approve, access the file system outside the vault, or reach the network except the configured model endpoint.
- **Per-case isolation at the data layer:** tools take no case parameter; the core injects the active case. Search indexes are per case.
- A11 is right. Add a **red-team corpus**: PDFs with white-on-white text, XLSX comments, CSV formula payloads (`=HYPERLINK(...)`), and filenames containing instructions.

### 8.4 Local versus cloud models

| Option | Pros | Cons | Recommendation |
| --- | --- | --- | --- |
| Local small models (via llama.cpp/Ollama-class runtimes) | Privacy, offline, no per-call cost | CA office PCs typically lack GPUs [Assumption]. Weak at complex table extraction. Large downloads. Support burden | **Optional** for classification, embeddings and redaction. Not the default extractor |
| Cloud frontier models with zero data retention | Best extraction and reasoning. Fast to build | Data leaves the device. DPDP and ICAI confidentiality considerations. Cost per page | **Default for extraction and explanation, opt-in per client**, with minimised context (crop regions, mask PAN/Aadhaar/account numbers before sending), ZDR contracts, and India data residency where offered. OpenAI reports India inference residency for ZDR organisations [Source: secondary, verify]. Verify each vendor's current terms |
| No model ("manual mode") | Zero data risk | Slower | **Always available** (SE01 is right) |

Under the DPDP Act, cross-border transfer is permitted except to countries the government restricts. The **CA firm is the data fiduciary**. If Folio's hosted components process personal data, Folio is a **processor** under a contract with the firm [Assumption, confirm with counsel].

### 8.5 MCP, ChatGPT apps, Codex skills

- **"ChatGPT plugins"** were retired by OpenAI in 2024 [Assumption, widely reported]. The current mechanism is **apps built on MCP**. Don't plan around plugins.
- **MCP:** use it **internally** as the tool contract between the agent runtime and the core. It is a clean, typed boundary. Exposing Folio as an MCP server to external desktop assistants is a **V5 option**: it sends case data to that assistant's cloud and loses Folio's approval UI, so treat it like any cloud inference (opt-in, per case, read-only tools first).
- **Codex/Claude Code skills** are **developer tooling**, not product features. They are useful for you: skills for "add a rule with golden tests", "update schema mapping for new ITR JSON", "regenerate concordance". Don't mention them in the product spec.

---

## 9. Tax domain and regulatory gaps

> All rule statements below need confirmation by the engaged CA against the operative text for the year. I flag where commentary conflicts.

### F-40 · No independent validation strategy beyond golden cases
**Severity:** Critical · **Spec:** TX05, A09, V3 · **Basis:** Assumption

- **Recommendation:** Three independent oracles:
  1. **Official utility round-trip:** for each golden case, export ITR JSON, import it into the department's offline utility or the online "import JSON" flow, and compare the computed tax, interest and schedule totals field by field. The utility's own validations act as a second check. (Never submit test returns.)
  2. **Hand computations** by the CA partner in a spreadsheet template, independently of the code.
  3. **Competitor parity** (optional): the same inputs in one incumbent product, to flag divergences for investigation, not as truth.
  Add **property-based tests**: monotonicity (more income never lowers tax, except via documented reliefs), conservation (shares in = shares out + closing), and rounding invariants (s. 288A/288B-style rounding at defined stages; confirm the new-Act equivalents).
- **Acceptance:** For every supported fixture: engine = utility = hand computation to the rupee, or a documented, reviewed explanation exists.

### F-41 · Residential status is assumed, not determined
**Severity:** High · **Spec:** P02, TX04 · **Basis:** Assumption

- **Problem:** ROR/RNOR/NR drives taxation of foreign income, Schedule FA applicability and form choice. Tech employees move often (US assignments, returns to India), and RNOR status changes foreign-income taxation materially. The spec says "confirm residence" but provides no workflow.
- **Recommendation:** A residence module with day counts per tax year (and the prior years needed for RNOR tests), the 182-day and 60/120-day rules with the Indian-income threshold, deemed residency, and evidence attachments. CA override with a reason. Block export if status is unconfirmed.
- **Acceptance:** Fixtures covering returning-NRI RNOR, mid-year departure and a deemed resident produce the expected status with traceable day counts.

### F-42 · Equity compensation edge cases under-specified
**Severity:** High · **Spec:** TX03, A07 · **Basis:** Assumption + Source: secondary (FX rules)

The spec's TX03 ledger is the right abstraction. Make these cases explicit fixtures:

- **Perquisite at vest/exercise** comes from payroll (Form 16/12BA). FMV rules differ for shares listed in India versus not listed in India, and **foreign-listed shares count as "not listed on a recognised stock exchange in India"** for several purposes. Confirm the FMV rule the employer applied; don't recompute.
- **Cost of acquisition = FMV taken for perquisite** (s. 49(2AA) under the 1961 Act; confirm the 2025 Act equivalent). The engine must **tie each lot's basis to the payroll perquisite**, not to the broker's cost basis (US brokers often report $0 or the vest price, and often the wrong figure for Indian purposes).
- **Holding period** from allotment/vest date. Foreign shares are treated as unlisted for Indian holding-period purposes: **> 24 months is long-term**. After 23 July 2024, LTCG is at 12.5% without indexation and STCG at slab rates [Assumption: confirm for the year].
- **FX conversion:** commentary broadly cites the SBI TTBR on the **last day of the month preceding** the relevant event (Rule 115 → Rule 206 under the 2026 Rules), but **disagrees** on the date for converting cost of acquisition and on the perquisite leg (payroll TDS rule versus the general rule) [Source: secondary]. This is a **CA-policy decision** to record per engagement with a cited basis, not something to hard-code silently.
- **Sell-to-cover**: shares withheld or sold for tax at vest are a disposal (usually small gain or loss). Missing these is the most common share-balance error [Assumption].
- **ESPP**: discount perquisite at purchase; cost = FMV at purchase.
- **Dividend reinvestment**, **stock splits** (rescale lots), **spin-offs**, and **currency of fees**.
- **Eligible-startup ESOP deferral** (TDS deferral provisions). Detect and block in MVP.
- **Buyback**: for **1 Oct 2024 – 31 Mar 2026** buyback proceeds were taxed as deemed dividend, with the cost of shares available as a capital loss. From **1 Apr 2026** proceeds are again capital gains (Finance Act 2026), with additional promoter-level provisions [Source: secondary, rates conflict]. FY 2025–26 fixtures must include the deemed-dividend variant.
- **Acceptance:** A07 plus fixtures for each bullet, with shares reconciling to the broker's closing balance and every lot basis linked to a payroll observation or an explicit CA override.

### F-43 · Schedule FA, FSI, TR and foreign tax credit are under-specified
**Severity:** High · **Spec:** TX04, A08 · **Basis:** Verified (CRS in AIS); Source: secondary (FAST-DS, Form 44)

- **Schedule FA** for resident (ROR) individuals reports **calendar-year** holdings (CY ending within the relevant tax year), including **initial value, peak value during the period, closing value, gross amounts paid or credited, and proceeds**, per account and per entity/equity holding. Unsold RSU shares and foreign bank or brokerage cash balances are reportable. Treatment of unvested RSUs is debated: make it a CA-policy flag. The prescribed FX rate convention for FA values must come from the form instructions for the year.
- **Peak value** requires **daily or monthly position history** (holdings × price × rate), not just year-end statements. This is a non-trivial data-acquisition requirement the spec omits.
- **AIS now displays CRS/FATCA information** about foreign accounts (CBDT OM, 17 July 2026; CY 2025 data expected Sept–Oct 2026) [Verified]. The department can now match foreign accounts. **Reconcile Schedule FA against AIS-CRS** as a mandatory check.
- **FAST-DS 2026** (disclosure window to 31 Dec 2026) targets exactly this population, including RSU holders whose shares were omitted from Schedule FA [Source: secondary]. That is evidence of demand. Folio should at least detect past-year omission and route it to a CA decision (updated return / scheme / other).
- **FTC:** credit is limited to the lower of the foreign tax and the Indian tax on that income, computed **per source country and per income**, and it requires the FTC form. Under the 1961 Rules that is **Form 67**, which may be filed up to the **end of the assessment year** if the return was filed under s. 139(1)/(4) (Rule 128(9) as amended). Under the 2026 Rules commentary reports **Form 44 (Rule 76)** [Source: secondary]. US dividend withholding at the treaty rate versus the statutory rate: if the taxpayer had no W-8BEN, excess withholding is **not creditable** in India and needs a US refund claim. Flag it.
- **Acceptance:** A08 plus: a peak-value computation traceable to position history, AIS-CRS reconciliation with every reported foreign account mapped or dispositioned, and an FTC computed per country and per income with Form 67/44 data export.

### F-44 · Rebate, surcharge and special-rate interactions
**Severity:** Medium · **Spec:** TX02 · **Basis:** Source: secondary
- **87A rebate** (new regime, AY 2026–27: limit ₹12 lakh, max ₹60,000) **cannot offset tax on special-rate income such as s. 111A/112 gains** from AY 2026–27, per the Finance Act 2025 amendment. Earlier years carry ITAT rulings in the taxpayer's favour [Source: secondary]. Year-specific logic.
- **Surcharge** caps on capital-gains and dividend portions, marginal relief, and new-regime surcharge caps. Classic sources of off-by-a-few-thousand errors.
- **Acceptance:** Boundary fixtures at each slab, rebate and surcharge threshold ± ₹1.

### F-45 · Carried-forward losses and prior-year dependencies
**Severity:** High · **Spec:** P02 ("prior-year lots"), UX02 · **Basis:** Assumption
- Loss set-off and carry-forward (Schedule CFL), unabsorbed amounts and the conditions on timely filing must be imported from prior ITR JSONs and tracked across the **1961 → 2025 Act transition**.
- **Acceptance:** A prior-year LTCL imported from a 1961-Act return is set off in TY 2026–27 with the correct ordering and a reference to the source return.

### Other gaps to add to TX02
- Multiple employers in a year (aggregated standard deduction and TDS); **Form 12BB** declarations (old regime).
- **Exempt income** reporting; agricultural income for rate purposes.
- **Clubbing** (spouse or minor income), a common source of AIS mismatch.
- **Interest on income-tax refund** (taxable) appearing in AIS.
- **Advance tax instalment schedule** and interest u/s 234C, important with lumpy RSU sales.
- **Due date as data**: circulars do move due dates (e.g., Circular 07/2026 changed audit-related dates [Source: secondary]).

### 9.1 Regulatory update process (RU01–RU03 elaborated)

```mermaid
flowchart LR
  S[Sources: incometax.gov.in downloads · incometaxindia.gov.in notifications/circulars · e-Gazette · Finance Bill/Act · CBDT press releases · utility changelogs · schema/validation-rule files] --> W[Watcher: scheduled fetch, hash, archive bytes]
  W --> D[Diff + classify: schema / validation / rate / form / procedural / proposal-only]
  D --> Ag[Agent: change summary, affected fields & fixtures, draft test cases, concordance updates]
  Ag --> CA[CA review: interpretation memo, effective dates, applicability, conflicts]
  CA --> Eng[Engineer: rule-pack change + tests in PR]
  Eng --> V[Validation: golden suite · utility round-trip · replay of finalized snapshots]
  V --> Sign[Signed release · staged rollout · release notes citing sources]
  Sign --> Cases[Open cases flagged: 'new rules available' · preview diff · re-verify]
```

Principles:
- **Proposal ≠ law.** Budget-day proposals are stored as `status: proposed` until the Finance Act is enacted and notified. The agent must never activate them.
- **Effective-dating:** every rule has `law`, `tax_year`, `effective_from`, `effective_to`, `supersedes`, and a citation with a document digest.
- **Retrospective amendments** create a new rule version. Finalized snapshots never change. Affected cases get a "re-evaluation available" issue.
- **Conflicting interpretations** (e.g., FX date for cost) are **policy switches** with a default, a cited rationale and per-engagement override. They are not code forks.
- **Rollback:** previous pack versions remain installable, and snapshots pin pack digests.

---

## 10. Security and privacy assessment

### 10.1 Applicable obligations (summary)

| Area | Obligation | Status / basis |
| --- | --- | --- |
| DPDP Act 2023 + DPDP Rules 2025 | Notified 13 Nov 2025. Board provisions immediate. Consent Manager rules at 12 months (~Nov 2026). **Core obligations (notice, security safeguards, breach notification, retention, cross-border) from 13 May 2027** | [Source: secondary, consistent across firms] |
| Role mapping | CA firm = data fiduciary. Folio = processor for any hosted processing (relay, rules, ERI client, cloud LLM proxy) | [Assumption: counsel to confirm] |
| IT Act s. 43A / SPDI Rules 2011 | "Reasonable security practices" for sensitive personal data (financial info). Whether SPDI continues during the DPDP transition is debated | [Source: secondary, unsettled] |
| CERT-In Directions (2022) | Incident reporting within 6 hours for covered service providers. Applies if Folio operates hosted services | [Assumption: confirm applicability] |
| ICAI Code of Ethics | Confidentiality of client information. Professional responsibility for output regardless of tools | [Source: secondary] |
| ERI terms | Taxpayer consent for add-client. Due-diligence certificate. Data-handling conditions in the intermediary order | [Verified: types and certificate. Terms: read the order] |
| Aadhaar | Avoid storing full Aadhaar numbers beyond what return preparation needs. Mask in UI and logs | [Assumption: confirm with counsel] |

### 10.2 Threat model

| # | Threat | Vector | Impact | Key controls |
| --- | --- | --- | --- | --- |
| T1 | Laptop theft / disk image | Physical | Bulk taxpayer data leak | Full vault encryption, app-level unlock (F-34), auto-lock |
| T2 | Infostealer malware as user | Pirated software, phishing | Vault exfiltration | Passphrase-wrapped keys, minimal plaintext temp, short unlock windows, guidance to firms |
| T3 | Malicious document | Crafted PDF/XLSX exploiting parser | Code execution | Parsers in a sandboxed process with no network, memory-safe libraries (Rust/pdfium in a sandbox), macro/external-link stripping, size/page limits |
| T4 | Prompt injection | Text in statements/emails | Cross-case leak, unwanted action | §8.3: no side-effect tools, case-scoped tools, delimited data channel, red-team corpus |
| T5 | Cross-client leakage | Bugs in search/cache/agent memory | Confidentiality breach | Per-case DB/index or enforced case_id scoping in the data-access layer, no global embeddings, tests (A11) |
| T6 | Cloud model provider exposure | Retention, training, subpoena | Confidentiality | Opt-in per client, minimised and redacted context, ZDR, residency where available, provider register |
| T7 | Relay compromise | Hosted service breach | Ciphertext only | E2EE to case key, short-lived links, no server-side decryption keys |
| T8 | Supply-chain / update compromise | Malicious update or rule pack | Silent miscalculation or exfiltration | Code signing, signed rule packs with separate keys, reproducible builds where feasible, SBOM, dependency pinning |
| T9 | Insider (article assistant) misuse | Legitimate access | Snooping, data theft | Roles (V5), per-case access, audit log of views/exports, export watermarking |
| T10 | Credential mishandling | Client passwords in chat/notes | Account takeover, liability | Never collect (ON01 right). Detect password-like strings in comments and warn |
| T11 | Spreadsheet/CSV export injection | Formula payloads in exported XLSX/CSV | Code execution on CA/client PC | Prefix-escape `= + - @` in exports (SE03 mentions sanitising; make it a test) |
| T12 | Data retention creep | Years of client data on laptops | Breach blast radius, DPDP non-compliance | Retention policy per firm, purge with crypto-shredding, legal hold |

### F-60 · Case isolation must be enforced below the application layer
**Severity:** High · **Spec:** AR02, A11 · **Basis:** Assumption
- **Recommendation:** Either **one SQLCipher database per case** (simplest strong isolation; a separate small practice DB holds the index of cases) or a single DB with a mandatory case-scoped repository layer and property tests asserting that no query crosses cases.
- **Acceptance:** A fuzzed agent session with injected "fetch client X" instructions cannot surface any byte of another case. Verified by a canary-token test.

### F-61 · Diagnostics and crash reporting can leak PII
**Severity:** Medium · **Spec:** SE01, SE02
- **Recommendation:** Crash reports are opt-in, scrubbed (no paths with client names, no document text) and previewable before sending.
- **Acceptance:** A crash during parsing of a PDF named after a client produces a report containing neither the name nor any document content.

---

## 11. Competitive analysis

Facts are from public listings and press as of 2026. Features and prices must be confirmed with vendors; listings are often stale.

| Product | Segment | Public pricing signal | Strengths | Gaps Folio can exploit [Assumption unless noted] |
| --- | --- | --- | --- | --- |
| **CompuTax** (Taxmann) | CA desktop, full suite | Price on request [Source: secondary] | Brand, breadth (ITR, TDS, audit), Taxmann content | Legacy UX, manual reconciliation, weak evidence trace |
| **Winman** CA-ERP | CA desktop | ~₹9.8–14.8k licence [Source: secondary] | Imports 26AS/AIS/Form 16 [Source: secondary], practice management | Same as above. Foreign equity handling likely manual |
| **Saral TaxOffice** (Relyon) | CA desktop | from ~₹5.5–8.8k [Source: secondary] | Low price, wide install base | Same |
| **Genius** (SAG Infotech) | CA desktop | ~₹7k/yr [Source: secondary] | Price, breadth | Same |
| **Spectrum, KDK, others** | CA desktop | similar band [Assumption] | Breadth | Same |
| **Clear (ClearTax) / ClearTax for CAs** | Cloud, consumer + professional | Freemium / subscription [Assumption] | Brand, cloud, AI features marketed [Source: secondary], ERI | Cloud-only (privacy-sensitive CAs), generic for complex foreign cases |
| **Quicko, Tax2win, EZTax, TaxBuddy** | Consumer / assisted | Per-return | ERIs, consumer UX, APIs (Quicko publishes developer docs on prefill JSON [Source: secondary]) | Not built for CA review workflows |
| **Taxilya, TaxReplies, TaxGPT, Vyapar TaxOne** | AI-native for CAs | Various | AI drafting (notices), research, practice automation [Source: secondary] | Not evidence-first ITR computation for complex salaried cases |
| **Department tools** (offline utility, AIS, "Kar Saathi" AI assistant) | Free | Free | Authoritative, prefill | No CA workflow, no reconciliation working papers |
| **Excel** | Everyone | Free | Flexible, what CAs actually use for RSU/FA today | No evidence links, error-prone. **This is the real incumbent for the wedge** |

**Positioning:** "The evidence-traceable workbench for complex salaried returns: RSUs, foreign assets, foreign tax credit. Works alongside your filing software. Your clients' data stays on your machine."

**Moat over time:** (1) a library of tested parsers for foreign stock-plan and broker layouts, (2) the golden-case corpus validated against the utility, (3) the rule-pack pipeline across two Acts, (4) CA trust built through a no-surprises audit trail.

---

## 12. Prioritized implementation roadmap

### 12.1 Experiments first (4–6 weeks total, before any production build)

| # | Experiment | Question answered | Pass criterion |
| --- | --- | --- | --- |
| E1 | **Extraction bake-off** on ~40 de-identified documents: Form 16 (TRACES Part A + varied Part B), 26AS PDF, AIS JSON + PDF, CAMS/KFin CAS, 2 Indian broker tax P&Ls, E*TRADE/Fidelity/Schwab statements and gain/loss reports, 3 bank FD certificates | Can LLM + validators extract with evidence spans at acceptable accuracy and cost? | ≥ 98% field accuracy after validators. 0 unvalidated wrong commits. Cost and latency per document measured |
| E2 | **Utility round-trip** for 5 hand-built ITR-2 cases (AY 2026–27, 1961 Act) | Can we generate schema-valid JSON that the utility imports, and match its computed tax? | Import succeeds. Tax matches to the rupee |
| E3 | **Schedule FA peak-value** reconstruction from one real-format broker history | Is peak value computable from typically available data? | Peak and closing reproduced versus the CA's manual workpaper |
| E4 | **Packaging spike**: Tauri + SQLCipher + OS OCR + signed installer on a low-spec Windows 10/11 PC | Do install, AV and performance hold? | No AV flag. OCR 1 page < 3 s. Installer < 80 MB |
| E5 | **ERI feasibility memo** from the current ERI API spec and intermediary terms | Local vs hosted ERI client? Prefill/AIS available? | Written go/no-go |
| E6 | **Pilot CA interviews** (5–8 CAs with RSU/foreign clients) with the current demo plus an E1/E3 output mock | Will they pay, how much, and for what deliverable? | ≥ 3 CAs commit to a paid pilot for the 2027 season |

### 12.2 Milestones (solo developer with coding agents)

| Milestone | Scope | Depends on | Estimate |
| --- | --- | --- | --- |
| **M0 · Foundations** | Engine skeleton (pure TS/Rust lib), rule-pack format with law/year/effective-dating, golden-test harness, data model §7.3, event log, case-per-DB vault, signed builds | E2, E4 | 5–7 weeks |
| **M1 · Evidence intake** | Drag-drop/folder/downloads-watch ingest, password-protected PDFs, PDF viewer with bbox highlight, XLSX/CSV with Indian formats (F-20/21), AIS/TIS/prefill JSON parsers, observations + facts, dedupe | M0, E1 | 7–9 weeks |
| **M2 · Equity & foreign ledger** | Accounts, instruments, lots, FX-rate evidence, vest/sell-to-cover/sale/dividend events, payroll tie-out, balance checks, 3–4 template parsers for the top stock-plan/broker layouts + LLM-assisted mapping for others | M1 | 8–10 weeks |
| **M3 · Computations (wedge)** | Residency module, foreign and Indian CG, FSI/TR/FTC with Form 67 → 44 data, Schedule FA with peak values, AIS/CRS reconciliation, 87A/surcharge interactions for supported scenarios, both Acts where needed | M2, CA partner (F-04) | 8–12 weeks |
| **M4 · Review & outputs** | Evidence inspector, issues/follow-ups/readiness (F-22), proposals with impact preview, working-paper PDF/XLSX, schedule JSON export validated against schema, utility round-trip CI | M3 | 5–7 weeks |
| **M5 · Pilot hardening** | Backup/restore, retention/purge, crash-safe jobs, accessibility, practice queue (F-26), telemetry-free diagnostics, DPA/EULA, consent records | M4 | 4–6 weeks |
| **M6 · Agent assist** | Orchestrator with typed tools, selection-based actions, explanations by reference, extraction proposals, eval suite, cloud opt-in with redaction | M1 onwards (can start in parallel after M2) | 5–7 weeks |
| **M7 · Taxpayer relay** | E2EE upload links, checklist sync | M1 | 4–5 weeks |
| **Season 2027 pilot** | 3–5 CAs, TY 2026–27 new forms. Expect 2–4 weeks of rush work when forms and schemas drop | M0–M5, M7 nice-to-have | Apr–Jul 2027 |
| **Later** | Full ITR-2 JSON, ERI Type 2 prefill/filing, firm sync, notices/ITR-U, more forms | Pilot outcome, ERI approval | 2027 H2 → 2028 season |

**Critical path:** E1/E2 → M0 → M1 → M2 → M3 (gated by the CA partner and by new-Act form notification) → M4 → M5. Sum ≈ **37–51 weeks** of focused work, which is tight for an April 2027 start. **Realistic plan:** pilot **in the 2027 season with M0–M4 for a restricted cohort** (ROR, salaried, US-listed RSUs/ESPP, one or two brokers) and accept rough edges. Ship M5–M7 progressively.

### 12.3 What to stop or postpone (overengineering)

| Item | Why postpone |
| --- | --- |
| Portal/browser automation connectors (IN05, V4) | Brittle, terms risk. Downloads-watch gives 80% of the value (F-37) |
| Multi-agent orchestration (Objective 9 agents, V2 "specialized agents") | One orchestrator plus pipelines suffices (F-46) |
| Automated regulatory monitoring with code proposals | Start with a watcher + diff + manual CA memo. Add agent drafting after a season |
| Local LLM bundling | Hardware reality. Keep manual mode plus opt-in cloud |
| Split panes/detachable windows, saved compare views, user-defined columns (UX03/UX05 extras) | Nice, not decisive for a pilot |
| Direct filing (TX06) | Requires ERI. Manual upload is acceptable to CAs in year 1 |
| Full UX09 five-stage lifecycle with fork-on-change | Keep "finalize freezes snapshot". Defer forking UI |

---

## 13. Estimated development effort and operating costs

All figures are **estimates [Assumption]**. Confirm current vendor pricing before budgeting.

### 13.1 Effort

| Phase | Solo + coding agents | Notes |
| --- | --- | --- |
| Experiments E1–E6 | 4–6 weeks | Also produces the first golden fixtures |
| Wedge MVP (M0–M5) | 9–12 months | The tax engine and parsers dominate. UI is ~25% |
| Agent assist + relay (M6–M7) | +2–3 months, partly parallel | |
| Full ITR-2 filing-grade JSON (one year, one law) | +3–5 months | Schedules beyond the wedge, all validations |
| Each new tax year (maintenance) | 4–8 weeks per year for supported forms | Forms, schemas, validation rules, rates, concordance |
| ERI integration | 2–3 months engineering + approval lead time | Plus compliance overhead |

**Coding agents help most** with UI, parsers for known layouts, test scaffolding, schema-to-type generation and migration code. **They help least** with interpretive tax logic, extraction-quality tuning on messy real documents and security design, which need human judgement and a CA.

### 13.2 Operating costs (per year, early stage)

| Item | Estimate | Notes |
| --- | --- | --- |
| CA domain partner (retainer) | ₹6–18 lakh | Or equity. Non-negotiable (F-04) |
| Code-signing certificates (Win EV or cloud signing + Apple Developer) | ₹40k–1.2 lakh | |
| Hosted relay + rule/update distribution (India region, small) | ₹30k–1.5 lakh | Ciphertext storage, low compute |
| Security review / pen test before real data | ₹2–6 lakh | Independent firm |
| Legal (EULA, DPA, privacy notice, ERI terms review) | ₹1.5–4 lakh | |
| ERI registration incl. ISA/CISA due-diligence certificate | ₹50k–2 lakh | Fee cited as ₹4,000 [Source: secondary]. The certificate dominates |
| Professional indemnity insurance | Quote needed | Strongly advised |
| **Cloud LLM inference** | **≈ ₹10–₹150 per complex return** | Assumes 20–150 pages per case through vision extraction, with template parsers removing most repeat documents over time. Measure in E1 |

### 13.3 Pricing and distribution

- **Pricing:** avoid competing on the ₹5–15k/year anchor. Options:
  - **Per complex return:** ₹500–₹2,000 per return that uses the equity/foreign pack [Assumption: validate in E6]. This aligns with CA fees for these cases.
  - **Firm subscription:** ₹25–60k per season including N complex returns, plus overage.
  - Keep basic document review **free for the first season** to drive adoption.
- **Distribution:** CA communities (ICAI branch study circles and CPE sessions on foreign assets and RSUs, CA WhatsApp/Telegram groups), content on Schedule FA/FAST-DS/CRS-in-AIS, and partnerships with firms serving tech employees in Bengaluru, Hyderabad, Pune and NCR. Note ICAI restrictions on how **CAs** advertise. That affects co-marketing with CAs, not Folio itself.
- **Commercialisation dependencies:** CA partner availability; new-Act forms and schemas timing (spring 2027); ERI approval (for filing and prefill); DPDP readiness by May 2027; code-signing identity (needs a legal entity).

---

## 14. Suggested additions and corrections to SPEC.md

| Spec ID | Change | Finding |
| --- | --- | --- |
| Review brief | Add question 6: "Does the case's law (1961 vs 2025 Act) and tax year appear on every figure, export and citation?" | F-01 |
| P01 | Replace "export a reviewed draft" with a concrete buyer outcome: working papers + schedule JSON for the supported cohort | F-03 |
| **P02** | Change reference cohort to **Tax Year 2026–27 (Income-tax Act 2025)**. Retain AY 2026–27 as 1961-Act regression. Add residency determination as an in-scope prerequisite | F-01, F-41 |
| P03 | First usable increment = **equity & foreign-asset compliance pack**, not generic reconciliation | F-03 |
| Users | Add **"Firm admin"** (retention, backups, user management) and **"CA domain reviewer"** (rule sign-off) | F-04 |
| UX01 | Add practice queue requirements and 500-case performance target | F-26 |
| UX06 | Every foreign figure shows native amount, rate, rate date, rate source digest and rule | F-25 |
| UX08 | Disallow no-op proposals. Add "confirm with disposition" and reason codes | F-23 |
| UX09 | Follow-ups are first-class, blocking-capable tasks. Header must never read "Reviewed" with a blocking follow-up open | F-22 |
| IN01 | Add Indian numeric/date formats, preamble/footer detection and password-pattern hints | F-20, F-21, MFR-15 |
| IN02 | Add AIS/TIS/prefill **JSON** as first-class formats and CRS sections of AIS | MFR-03 |
| IN05 | Replace portal automation with **downloads-folder watch** and ERI-only APIs. Remove AA as an option for CA firms (FIU eligibility) | F-02, F-37 |
| ON02 | Add ERI Type 2 as a business prerequisite with lead time | F-05 |
| ON04 | Add a **taxpayer E2EE upload relay** | F-29 |
| TX01 | Add `law` and `period` to every rule and field. Add FX-convention **policy switches** with citation | F-01, F-42 |
| TX02 | Add the items in §9 "Other gaps", 87A special-rate bar, surcharge caps, 234A/B/C, CFL | F-44, F-45 |
| TX03 | Add sell-to-cover, ESPP, splits, buyback deemed-dividend window (1 Oct 2024–31 Mar 2026), payroll-basis tie-out | F-42 |
| TX04 | Add calendar-year FA period, **peak value from position history**, AIS-CRS reconciliation, Form 67 → Form 44 transition, non-creditable excess withholding | F-43 |
| TX05 | Add **official utility round-trip** as a mandatory oracle | F-40 |
| AR01 | Replace Python worker with a pure engine library (TS or Rust). OS-native OCR. Per-case DB | F-33, F-60 |
| AR01 table | Add Account, Instrument, Lot, LotMovement, FxRate, Fact entities | F-35 |
| AR05 | Add UUIDv7 IDs and an event log designed for future sync | F-36 |
| RU01 | Add explicit `proposed / enacted / notified / effective` states | §9.1 |
| SE01 | Add per-client AI consent record. Redaction before cloud calls | F-06, §8.4 |
| SE02 | App-level unlock and crypto-shredding per case | F-34 |
| SE04 | Add DPDP timeline (core obligations 13 May 2027) and breach-notification runbook | §10.1 |
| Delivery table | Insert an **Experiments** phase (E1–E6) before V1. Move connectors to "evaluate", not "build" | §12 |
| Acceptance | Add A21 (Indian formats), A22 (dual-law computation), A23 (utility round-trip), A24 (AIS-CRS reconciliation), A25 (peak value), A26 (residency) | various |
| References | Add the Income-tax Act 2025 and Income-tax Rules 2026, the CBDT section concordance, DPDP Rules 2025 and the ERI intermediary order | F-01 |

---

## 15. Open questions requiring decisions

| # | Question | Options | My recommendation |
| --- | --- | --- | --- |
| Q1 | **Wedge or full suite?** | (a) Equity/foreign workbench beside existing tools; (b) Full ITR-2 replacement | **(a)** for the 2027 season |
| Q2 | **Who is the CA domain partner**, and on what terms? | Retainer / equity / advisory | Name one before engine work |
| Q3 | **Legal entity and ERI application timing** | Now / after pilot | Form the entity now. Apply by Q2 2027 |
| Q4 | **Cloud inference default** | Off / opt-in per client / on with redaction | **Opt-in per client** with redaction and ZDR |
| Q5 | **Engine language** | TypeScript / Rust / Python | **TypeScript** unless you're fluent in Rust |
| Q6 | **Windows-first?** | Win / macOS / both | **Windows first**, macOS as a dev/test target |
| Q7 | **FX-rate convention defaults** for RSU cost basis and perquisite | Policy per engagement vs fixed | **Policy switch** with a CA-approved default and citation |
| Q8 | **Taxpayer relay**: build hosted E2EE relay in MVP? | Yes / email-only | **Yes, minimal**. It's the largest time saver |
| Q9 | **Pricing model** | Per complex return / firm subscription | Test both in E6 |
| Q10 | **Is the 2027 season the target**, accepting a restricted cohort? | 2027 restricted / 2028 broad | **2027 restricted** (ROR, salaried, US RSU/ESPP, ≤ 2 brokers) |
| Q11 | **Data retention default** for firms | 1 / 3 / 8 years | Decide with counsel. Note assessment and reassessment windows argue for multi-year retention |
| Q12 | **Firm sync architecture** | Office hub / India cloud E2EE / none | Design now (F-36), build after pilot |

---

## 16. Final recommendation

**Proceed, with a sharply narrowed scope and a re-baselined calendar.**

1. **Re-baseline to the Income-tax Act 2025 / Tax Year 2026–27** (2027 filing season), with the 1961 Act kept for carry-forwards, revisions and regression (F-01).
2. **Position Folio as the evidence-traceable workbench for complex salaried returns:** RSU/ESPP, foreign brokerage, foreign dividends, foreign tax credit, Schedule FA with peak values and AIS/CRS reconciliation. It works alongside the CA's existing filing software (F-03). Recent enforcement (CRS data in AIS, FAST-DS 2026) makes this the most urgent, highest-fee and least-served segment.
3. **Drop the aggregation fantasy.** Build guided taxpayer upload (E2EE relay), downloads-folder capture and official JSON parsers. Pursue ERI Type 2 as a business workstream (F-02, F-05).
4. **Before writing production code, run experiments E1–E6** over 4–6 weeks. Stop or pivot if extraction accuracy (E1) or CA willingness to pay (E6) fails.
5. **Engage a practising CA as an accountable domain partner** and make the **official utility round-trip** the standard of correctness (F-04, F-40).
6. **Keep the SPEC's best ideas**: evidence-linked figures, proposals versus approvals, deterministic arithmetic, export ≠ filing, no credentials, manual mode. They are the product.
7. **Simplify the AI:** one orchestrator, typed tools, structural hallucination controls and per-client cloud opt-in (F-46, F-47).

If the experiments pass, a solo developer with coding agents can realistically put a **restricted-cohort pilot in front of 3–5 CAs in the April–July 2027 season** and decide in August 2027 whether to expand to full ITR-2 filing and ERI for 2028.

---

## 17. Sources

Government / primary:
- Income Tax e-Filing: ERI registration help, https://www.incometax.gov.in/iec/foportal/help/eri/registration
- Income Tax e-Filing: Types of ERIs and services, https://www.incometax.gov.in/iec/foportal/help/eri/servicesavailable
- Income Tax e-Filing: ERI API specifications, https://www.incometax.gov.in/iec/foportal/api-specifications
- Income Tax e-Filing: Add client (ERI), https://www.incometax.gov.in/iec/foportal/help/addclient
- CBDT OM 17.07.2026, hosting of note on CRS in AIS, https://www.incometax.gov.in/iec/foportal/sites/default/files/2026-07/OM_17.07.2026_Hosting%20of%20Note%20on%20CRS%20in%20AIS.pdf
- CBDT Circular 7/2026, https://incometaxindia.gov.in/documents/d/guest/circular-7-2026-pdf
- Income Tax Department, Form 67, https://www.incometaxindia.gov.in/w/form-67
- Income Tax Department, Rule 115, https://www.incometaxindia.gov.in/w/rule-115-2
- Income Tax Department, AIS, https://www.incometaxindia.gov.in/annual-information-statement
- Department of Financial Services, Account Aggregator framework, https://financialservices.gov.in/account-aggregator-framework
- RBI, NBFC-AA Directions, https://www.rbi.org.in/Scripts/NotificationUser.aspx?Id=12936
- All India Radio, Income-tax Act 2025 assent and 1 April 2026 commencement, https://www.newsonair.gov.in/income-tax-act-2025-gets-presidents-assent-will-be-effective-from-1st-april-2026

Secondary (verify before relying):
- Income-tax Act, 2025 overview, https://en.wikipedia.org/wiki/Income-tax_Act,_2025
- CompuTax blog, ITR form selection AY 2026–27 and Income-tax Act 2025, https://www.computaxonline.com/blog/post/2026/05/26/itr-form-selection-guide-ay-2026-27-income-tax-act-2025
- ClearTax, Income tax changes from April 2026, https://cleartax.in/s/income-tax-changes-from-april-2026
- Business Standard, ITR-2 enabled for AY 2026–27, deadline 31 July, https://www.business-standard.com/finance/news/it-dept-enables-online-itr-2-filing-for-ay27-126052700849_1.html
- YourStory, DPDP Rules 2025 notified, 18-month rollout, https://yourstory.com/2025/11/digital-personal-data-protection-dpdp-rules-2025-rollout-over-18-months
- Bar & Bench, DPDP Rules 2025, https://www.barandbench.com/view-point/meity-notifies-final-digital-personal-data-protection-rules-2025
- Grant Thornton Bharat, DPDP phased obligations, https://www.grantthornton.in/en/insights/articles/dpdp-act-businesses-should-prepare-now-for-phased-obligations/
- FAST-DS 2026 explainers, https://eztax.in/foreign-assets-of-small-taxpayers-disclosure-scheme and https://taxfetchindia.com/blog/international-tax-compliance/foreign-asset-disclosure-scheme-2026-amnesty-deadline
- ClearTax, Foreign asset disclosure and penalty, https://cleartax.in/s/disclosure-of-foreign-assets-in-income-tax-return
- Business Today, Budget 2026 buyback taxed as capital gains, https://www.businesstoday.in/union-budget/story/budget-2026-i-t-dept-explains-why-share-buybacks-will-now-be-taxed-as-capital-gains-514091-2026-02-01
- Taxmann, Finance Bill 2026 buyback rules, https://www.taxmann.com/post/blog/opinion-finance-bill-new-buyback-tax-rules-and-shareholder-impact/
- Taxmann, CBDT extends time limit for Form 67, https://taxmann.com/post/blog/cbdt-extends-time-limit-for-furnishing-of-form-67-ftc
- Paasa, Form 67 now Form 44, https://paasa.com/blog/form-67-now-form-44.md
- TaxFetch, Rule 115/Rule 206 SBI TTBR guide, https://taxfetchindia.com/blog/taxation-time/rule-115-rule-206-sbi-ttbr-schedule-fa-exchange-rate-guide
- AllRatesToday, RSU/ESPP exchange rates, https://allratestoday.com/blog/rsu-espp-tax-india-exchange-rate/
- Taxmann, 87A rebate on 111A STCG, https://www.taxmann.com/post/blog/rebate-u-s-87a-allowed-on-stcg-taxed-under-section-111a
- Upstox, ITAT on 87A and STCG, https://upstox.com/news/personal-finance/tax/income-tax-dept-denies-section-87-a-rebate-on-20-lakh-stcg-under-the-new-tax-regime-taxpayer-wins-at-itat-know-the-full-case/article-200126/
- ClearTax, ERI explainer (fee), https://cleartax.in/s/e-return-intermediary-eri-income-tax
- Quicko API docs, Prefill JSON, https://quicko-api-docs.readme.io/reference/prefill-json
- OpenAI, Data residency in Asia, https://openai.com/index/introducing-data-residency-in-asia/
- CRN Asia, OpenAI API inference residency in India, https://www.crnasia.com/india/news/2026/openai-brings-api-inference-residency-to-india-addresses-enterprise-data-localisation-needs
- Techjockey / Techbloat listings for CompuTax, Winman, Saral, Genius pricing, https://techjockey.com/compare/computax-income-tax-software-vs-gen-genius-vs-winman-tds and https://www.techbloat.com/software/winman/
- Business Standard, Kar Saathi AI assistant, https://www.business-standard.com/finance/personal-finance/ai-powered-kar-saathi-launched-for-filing-taxes-features-access-explained-126041000463_1.html
- Taxilya, https://f4.fund/startups/taxilya · TaxReplies, https://techindex.law.stanford.edu/companies/15016 · ICAI AI use cases, https://ai.icai.org/usecases_details.php?id=121
- ICAEW, AI and client data confidentiality (UK comparator), https://www.icaew.com/regulation/regulatory-news/regulatory-news-2026-11/ai-and-client-data-complying-with-the-principle-of-confidentiality
- ICAI CA Journal, Cybersecurity and data protection framework for CA practices, https://cajournal.icai.org/article-details/securing-the-trust-quotient-a-cybersecurity-and-data-protection-framework-for-modern-ca-practices

**Not verified in this review (needs your follow-up):** the full ERI API catalogue (login-gated); whether ERI exposes AIS download; Anthropic and other vendors' India data-residency terms; ICAI-specific AI guidance text; the Income-tax Rules 2026 numbering for FA reporting and FX conventions; current ITR-U time limits; exact Finance Act 2026 buyback rates for promoters.
