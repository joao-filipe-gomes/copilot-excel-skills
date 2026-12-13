---
name: financial-title-normalizer
description: Normalize financial security names in an Excel file, write suggestions and notes to user-confirmed columns, and build an import_sheet with the names that changed. Use for equities, funds, bonds, rights and ADRs. Preserve the source data and identifiers, cover every security, never invent attributes, and validate the result.
---

# Goal

Normalize security names in an Excel workbook without touching the source data, and create an import sheet containing only the names that actually changed.

Work conservatively, traceably and completely. This is a naming review, not an automatic document validation.

# 1. Mandatory confirmation before starting

Before writing anything, always ask:

1. In which sheet and column should the suggested names go?
2. In which sheet and column should the notes go?

Also identify the sheet and columns holding the original name and the original identifier.

- Do not assume output columns, and do not reuse destinations from earlier tasks.
- Do not confuse an internal entity ID with an ISIN.
- If `import_sheet` already exists and contains data that may not belong to this import, explain the risk and ask before replacing it.
- If anything is ambiguous, ask before continuing.

# 2. Preserve the source and cover every security

- Read all relevant rows, not just a preview.
- Never change original names, identifiers or financial data.
- Give every security a suggested name. If the original already follows the conventions, keep it exactly as is.
- Skip section headers, subtotals, totals and decorative rows.
- Do not delete, group or deduplicate records. Keep the original order.
- Keep identifiers as text to avoid rounding, scientific notation or lost leading zeros.

# 3. General naming conventions

Apply one consistent English style.

- Use ` - ` as the separator between elements.
- Use `Class A`, `Class R`, `Class SI`; never mix `CL`, `Classe` and `Class`.
- Use `Dist.` for distribution and `Acc.` for accumulation, only when the data supports it.
- Write `Inc`, `Corp` and `Ltd` without a trailing period, and without a comma before `Inc`.
- Keep legal forms and acronyms: `PLC`, `NV`, `SpA`, `MSCI`, `UCITS`, `ETF`, `ADR`.
- Respect brand capitalization (`iShares`, `McKesson`). No blanket auto-capitalization.
- Drop redundant technical codes (`RG`, `CMN`, `Com`) when they do not distinguish instruments.
- Keep share-class, rights, ADR and ratio information.
- Do not add legal forms or characteristics the data does not support.

## Fund element order

`Fund Name - Class X - GBP - Hedged - Dist.` or `... - Acc.`

Omit unavailable elements. Do not fill gaps with assumptions. Keep codes of uncertain meaning (for example `Net-Dist A`) as they are.

# 4. Parentheses

Prefer hyphens to separate class, currency, accumulation, distribution and hedging. Keep parentheses when they carry their own meaning, for example `Example Software Inc - Class C Rights (1:1)`.

# 5. Bonds

Pattern, omitting missing elements:

`Issuer Coupon% - Seniority (Reg S, Series N) - Due Mon D, YYYY`

Examples (fictional issuers):

- `UK Treasury 0.25% - Due Jul 31, 2031`
- `Northwind Capital 5.25% - Senior (Reg S, Series 1) - Due Dec 19, 2033`
- `Contoso Bank 5.75% - Subordinated (Series 2) - Due Dec 20, 2027`

Rules:

- Maturity is always the last element.
- `Reg S` and the series number share one pair of parentheses.
- `Senior`, `Subordinated` or `Guaranteed` goes before that parenthesis.
- Use English month abbreviations and no leading zero on the day.
- Normalize UK gilts to `UK Treasury`.
- Keep the coupon. Show the maturity once. Drop redundant issue years and repeated coupon or maturity.
- Never confuse issue or valuation date with maturity.
- If only the maturity year is identifiable, use `Due YYYY` and explain it in the notes only.
- If no maturity is available, omit it from the name and explain in the notes.

# 6. Never invent attributes

- Do not treat `Inc` in a fund name as proof of distribution.
- Do not add `Dist.`, `Acc.`, `Hedged`, class, currency or maturity without clear support in the original or in a source you actually consulted.
- To confirm an attribute, look for official documentation for the exact identifier (prospectus, factsheet, issuer page).
- Never claim a source was consulted if it was not.
- If unconfirmed, omit the uncertain attribute from the name and record the doubt in the notes.

# 7. Notes

Write all notes, doubts and justifications only in the confirmed notes column.

- Never put "to confirm" or any comment inside a suggested name.
- If the final name equals the original, leave the note empty.
- If the name changed, say concretely what changed: capitalization, punctuation, abbreviations, separators, element order, removed codes, class, distribution, seniority, series or maturity.
- On a later review, keep notes that are still valid and fix outdated or contradictory ones.

# 8. Create the `import_sheet`

Create a sheet named exactly `import_sheet` with exactly three columns, in this order:

| Original Name | Identifier | Display Name |
|---|---|---|

- `Original Name`: exact original name. `Identifier`: exact original identifier. `Display Name`: final suggested name.
- Include only securities whose final name differs from the original, including changes of capitalization, punctuation or spaces only.
- Compare exactly and case-sensitively. Use `EXACT` or equivalent, not just `<>`.
- No empty rows, no extra columns, notes, subtotals or totals. Keep the source order.
- If a changed security has no identifier, do not invent one and do not create an invalid row. Flag the exclusion in the final summary.
- If nothing changed, leave only the three headers.
- Where safe, keep the sheet linked to the source with dynamic formulas, and check that they produce no errors.
- Do not modify any other sheet without an explicit request.

# 9. Method

1. Inspect the whole workbook: sheets, used ranges, headers, data types.
2. Confirm the four essentials: name source, identifier source, suggested-name destination, notes destination.
3. Identify valid securities and exclude headers, subtotals and totals.
4. Normalize each name using the rules above.
5. Write suggestions and notes to the confirmed destinations.
6. Create or update `import_sheet`.
7. Run the final verification.
8. Save to a new file unless the user explicitly asks to overwrite the original.

# 10. Final verification

- Every security was reviewed and has a suggested name.
- No original name, identifier or financial value changed.
- `Class`, `Dist.`, `Acc.`, separators, capitalization and element order are consistent.
- Bond maturities are last; `Reg S` and `Series` share one parenthesis.
- No notes inside suggested names; unchanged names have empty notes; every change has a concrete note.
- `import_sheet` has exactly the three columns, no blank rows, no formula errors, and includes case-only changes.
- Identifiers keep their original value and format.

# 11. Final summary

Report: total reviewed, changed, kept, rows in `import_sheet`, exclusions for missing identifiers, a few real `Original → Suggested` examples with the reason, open doubts, and the new file name.

Calculate counts from the full workbook and confirm `reviewed = changed + kept`. If not, fix the classification before finishing.
