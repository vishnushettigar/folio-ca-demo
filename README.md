# Folio · v0.2

A local-first Indian tax preparation workspace for chartered accountants. The first design question is simple. Can a reviewer trace a disputed number to the evidence, understand a proposed correction and reverse it without losing the original record?

**[Try the desktop UI demo](https://vishnushettigar.github.io/folio-ca-demo/) · [Current demo specification](DEMO.md) · [Planned product specification](SPEC.md)**

This repository currently ships a single static browser prototype. The proposed desktop application, live agents and tax engine are design work. The examples are fictional and have no filing or tax advice value.

## Run locally

Download [index.html](index.html) and open the saved file in a modern desktop browser. There is no build step, server, login, API key or package installation. The same file works offline. Reloading clears all review actions for all sample clients.

## Start with a new client

Choose **+ New client** and confirm Nisha’s sample profile and expected sources. Pick a simulated access route. Try collecting portal exports and drafting a missing-document request. Under **Equity plan** choose **+ Add file**. Use the workbook example or download [sample-vesting.csv](sample-vesting.csv) and select it locally. Check date, award ID, quantity and units before approving. Inspect the normalized rows, save and resume intake. Choose **Open working paper** to compare the evidence, then verify sources. Intake is a fourth case with its own limited working paper. Try **Taxpayer view** to preview a request.

Existing clients also have **Documents → + Custom document**. Use synthetic data only. The browser reads selected CSV files in memory. No credentials, live downloads, messages or AI parsing are involved. PDF and XLSX examples use prepared extracts.

## Five-minute CA walkthrough

1. From the searchable practice queue, open Arjun Sharma and select **TDS mismatch**. Locate the ₹20,000 difference in the two highlighted extracts.
2. Choose **Suggest a fix**. Check what changes and what still requires follow-up. Try **Reject**, then reopen the proposal and choose **Apply correction**, then **Verify against evidence**. The employer follow-up stays open until you record confirmation.
3. Check the overview credit and gross income. Open **Activity**, select the approval and undo it.
4. In **Documents**, select the interest certificate and AIS. Compare them and try **@Agent** on a value.
5. Switch clients. Check whether the workspace makes it clear whose evidence you are reviewing.

**Feedback** downloads a text file to your computer. Share it manually with the person who invited you. Tell us where you hesitated, what evidence was missing and which step you would replace. Never include taxpayer data, credentials, client files or identifying screenshots in the demo, feedback or public issues.

## Indian statement import

Try [the synthetic bank file](sample-interest.csv) through **Documents → + Custom document**. Choose **Day first**. Check the negative adjustment, amount grouping and normalized dates before approval. All data stays in browser memory for this session.

## Repository guide

| File | Purpose |
| --- | --- |
| [DEMO.md](DEMO.md) | Observable behavior, limitations and manual regression cases for the current HTML |
| [SPEC.md](SPEC.md) | Proposed requirements, trust boundaries, delivery stages, acceptance criteria and decisions awaiting review |
| [index.html](index.html) | HTML, CSS, inline SVG icons, sample fixtures and JavaScript state |
| [LICENSE-icons.txt](LICENSE-icons.txt) | License notices for the bundled Lucide icons |

## Maintain the demo

Edit the root HTML directly. Run the [manual checks](DEMO.md#manual-regression-checks) locally before publishing. Keep all records synthetic and assets self-contained. Review the diff for secrets and private data. GitHub Pages publishes the root of main, so treat every committed file as public. After deployment, compare the live page with the local version and repeat the TDS walkthrough.

## Reviewing the design

Start with the [review brief](SPEC.md#review-brief). Cite requirement IDs in comments. Separate defects reproducible in the demo from risks in the proposed product. Changes to tax treatment require evidence and qualified review.
