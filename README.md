<img src="assets/banner.png" alt="Copilot Excel Skills" width="100%">

Reusable skills (Markdown instruction files) for Copilot in Excel, focused on investment reporting and data quality.

> **What this shows:** How I turn recurring reporting work into reusable, rule-based instructions for Copilot in Excel: what to check first, what never to change, when to stop and ask.

A skill is a `SKILL.md` file that teaches the assistant to run one task the same way every time: what to check first, what never to change, when to ask, and what "done" means. The value is in the rules, not in a prompt.

## Skills

| Skill | What it does |
|---|---|
| [`financial-title-normalizer`](skills/financial-title-normalizer/SKILL.md) | Normalizes security names (equities, funds, bonds, rights, ADRs), writes suggestions and notes to confirmed columns, and builds an `import_sheet` with only the names that changed. |
| [`statement-reconciliation`](skills/statement-reconciliation/SKILL.md) | Reconciles PDF custodian statements against an Excel workbook: matches positions, fills clean market value and accrued income, explains material differences, and only closes when totals tie and the status is approved. |
| [`report-consistency-check`](skills/report-consistency-check/SKILL.md) | Review-only checks on a finished report workbook: totals and allocations agree across feeder sheets, inconsistent formulas, and product cost (TER) against a reference file by ISIN. Reports findings, never edits. |

## Design principles

- **Confirm before writing.** Output columns are never assumed.
- **Never touch the source.** Original names, identifiers and financial data stay as they are.
- **Never invent.** Uncertain attributes are left out of the name and explained in the notes.
- **Control totals.** The skill ends with a check: reviewed = changed + kept.
- **Traceable output.** Every change has a concrete note; unchanged rows have none.

## Examples

**Reconciliation.** [`examples/sample_reconciliation.xlsx`](examples/sample_reconciliation.xlsx) is a fictional account with six positions. The rule is clean market value + accrued income = statement total. Two items are flagged outside the 1% tolerance and explained in the comment column; the sheet closes with an unreconciled difference of 0 and status APPROVED.

**Report check.** [`examples/sample_report_check.xlsx`](examples/sample_report_check.xlsx) has planted issues for the skill to find: a typed Equities total that no longer matches the feeder sheets (495,000 against 500,000), a formula with a typed 1.02 factor, a hard-coded cost, and a TER that differs from the reference (0.75% against 0.65%).

**Naming.** [`examples/sample_titles.xlsx`](examples/sample_titles.xlsx) has 10 fictional securities, with suggested names, notes and the resulting `import_sheet`. All issuers and identifiers are invented.

| Original | Suggested |
|---|---|
| Northwind Plc Class A Dist Hedged GBP | Northwind Plc - Class A - GBP - Hedged - Dist. |
| Contoso Energy, Inc. | Contoso Energy Inc |
| UK Gilt 0.25% 2031 31/07/2031 | UK Treasury 0.25% - Due Jul 31, 2031 |

Result: 10 reviewed, 8 changed, 2 kept.

## How to use

Install the skill folder where your Copilot in Excel setup reads skills (the folder name must match the `name` in the front matter), then invoke it from Copilot in Excel by name. Check Microsoft's documentation for the current location.

No real client or company data is included in this repository.
