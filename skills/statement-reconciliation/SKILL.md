---
name: statement-reconciliation
description: Reconcile PDF custodian statements against an Excel reconciliation workbook. Match positions, fill Clean Market Value and Accrued Income, investigate material differences, document explanations, and validate totals, formulas and final status. Use for monthly or quarterly portfolio reconciliations across several accounts, sheets or currencies.
---

# Goal

Fully reconcile the positions and values of one or more PDF statements against the matching sheets of an Excel workbook, so that:

- each statement is mapped to the correct sheet;
- every position is correctly matched;
- Clean Market Value and Accrued Income are filled in;
- material differences are investigated and explained;
- formulas, structure and formatting are preserved;
- the reconciliation ends with nothing unreconciled and an approved status.

# Required inputs

- The reconciliation workbook.
- One or more PDF statements.
- The reconcilable statement total, stated in a known cell on each sheet.

# Layout confirmation (do this first)

Before filling anything, confirm with the user and write down:

- the cell holding the statement total;
- the column for Clean Market Value, the column for Accrued Income, the column for comments, and the column for the difference;
- the tolerance used for flagging differences (default below: ±1% for fixed income).

Never assume a layout from a previous run. If the cell with the total is not the reconcilable statement total, stop and ask.

# Core principles

1. Always work on a copy of the workbook.
2. Do not change structure, row order, formulas or formatting unless strictly required.
3. Do not create, delete, move or reorder sheets or rows without explicit instruction.
4. Never invent values, matches or explanations.
5. Use only information supported by the statement, the workbook or explicit user instructions.
6. Ask only when an ambiguity could materially change a value, a match, a classification or the conclusion.
7. Proceed without asking when the evidence makes the match unambiguous.

# Handling ambiguity

Ask for confirmation before filling or changing the workbook when:

- the PDF-to-sheet mapping is uncertain;
- the account, IBAN, currency or reference date cannot be identified;
- the statement and the workbook use different valuation dates or methodologies;
- two or more rows could match the same position;
- a position has no identifier and an insufficient description;
- the treatment of a movement or difference is not supported by the documents.

Do not ask when, even without an ISIN, description, quantity, currency, price and account make the match unambiguous.

# Process

## 1. Map each statement to the right sheet

Identify account or IBAN, statement date or period, currency and custodian. If the mapping is not unambiguous, ask before continuing on that sheet.

## 2. Read the statement in full

Extract, when available: statement date and currency, reconcilable total, security identifiers (ISIN and others), descriptions, quantities, prices, market value (clean or dirty), accrued income, cash components, receivables, holdbacks, forwards, pending settlements, fees, dividends, unsettled trades, and the valuation date and method.

Transactions and advices can be ignored unless needed to explain a position, a value or a special situation.

## 3. Validate the statement total

Determine whether the bank's figure is Clean Market Value, Dirty Market Value, Capital plus Income, or another total. The central rule:

**Clean Market Value + Accrued Income = reconcilable statement total**

In the workbook: `SUM(clean) + SUM(accrued) = statement total`.

Do not add accrued income twice when the bank's market value already includes it. If the composition of the total is unclear, ask.

## 4. Match positions

Priority order:

1. ISIN.
2. Other security identifiers.
3. Account or IBAN.
4. Description.
5. Quantity, currency, price and other attributes.

Rules: use the most objective identifier first; accept similar descriptions only when other attributes confirm the match; never assume a materially ambiguous match; do not fill headers, categories or subtotals that could duplicate values; keep the workbook's original row order.

## 5. Fill Clean Market Value and Accrued Income

If the statement shows Dirty Market Value:

**Clean Market Value = Dirty Market Value - Accrued Income**

If a position exists in the workbook but not in the statement:

1. First check whether the absence comes from a pending settlement, an unreflected trade, a valuation date difference, an account change or another special situation.
2. If the absence is confirmed and no special situation applies, enter 0 as the Clean Market Value.
3. Do not set accrued income to 0 automatically without checking how that position is treated.
4. Flag as pending any case where the absence cannot be confirmed safely.

Preserve all existing formulas. Only write into cells meant for manual input.

## 6. Analyze differences

Analyze the difference column, especially items outside tolerance. For each material difference, investigate where relevant: bank price, quantity, currency, exchange rate, valuation date and method, estimates, accrued income, cash, receivables, holdbacks, pending settlements, fees, dividends and unreflected trades.

Judge a difference by the percentage tolerance and the logic of the reconciliation, not by the monetary amount alone.

### Fixed income

- Fill Clean Market Value and Accrued Income separately.
- Do not add a comment only because the accrued amount is large.
- Default tolerance is ±1%, inclusive: differences from -1.00% to +1.00% need no comment on account of accrued alone.
- Investigate and comment only when the difference is below -1.00% or above +1.00%, or when there is an independent material error.

# Special situations

- **Income and capital:** identify how the statement separates them; confirm the sum equals the reconcilable total; avoid counting income twice.
- **Forwards:** determine whether the statement shows valuation, notional, unrealized gain or loss, or settlement amount. Do not use notional as market value unless the workbook says so. Flag differences in method, FX or valuation date.
- **Pending settlements:** check trade and settlement dates before concluding a position is missing.
- **Fees and dividends:** identify where they sit (cash, receivables, income). Do not attribute a difference to them without documentary support.
- **Receivables, holdbacks, cash:** name the specific component and amount. Avoid generic comments such as "diff = receivable" when the statement allows a precise one.
- **Private investments:** compare valuation dates and methods. Use `diff = [month] estimate` only when evidence shows the workbook holds an estimate from another period. If the cause cannot be determined, flag as pending.
- **Unreflected trades:** check trade and settlement dates; do not set the value to 0 before ruling out a timing difference.
- **Different valuation dates or methods:** state both clearly; do not compare non-equivalent values without explaining the gap.

# Comments in the comment column

Comment only on material differences or items that need justification. Keep comments short, objective and verifiable.

- Listed securities: `diff = stmt px of [currency] [price]`
- Quantity difference: `diff = stmt qty of [quantity] and stmt px of [currency] [price]`
- Private investments: `diff = [month] estimate`
- Cash, receivables, holdbacks, other components: name the component and, when available, the amount.

If the evidence is insufficient, record the item as pending. Never invent an explanation.

# Formula and structure checks

Confirm that there are no formula errors or broken references, original formulas were not overwritten, no duplicates were introduced via categories, headers or subtotals, totals per position and per sheet are consistent, and structure, formatting and row order are unchanged.

# Completion criteria

A sheet is complete only when:

- `SUM(clean) + SUM(accrued)` equals the statement total;
- the unreconciled difference is 0;
- the status shows approved;
- every material difference that needs a comment has one;
- fixed-income differences inside tolerance have no unnecessary comments;
- there are no formula errors;
- no ambiguous match or special situation remains unresolved.

If any criterion fails, do not declare the reconciliation complete.

# Output

Save the reconciled workbook as a new file, preserving the original. Report per sheet: sheet name, linked statement, account or IBAN, statement date and currency, statement total, total clean market value, total accrued income, the sum of both, the difference against the statement total, the final status, and any pending items.
