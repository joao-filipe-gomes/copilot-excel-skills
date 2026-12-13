---
name: report-consistency-check
description: Review-only checks on a finished portfolio report workbook before it goes to a reviewer. Confirms totals and asset-class allocations agree across the sheets that feed the main sheet, finds inconsistent formulas, and compares each security's product cost (TER) with a reference file by ISIN. Reports findings, never edits.
---

# Goal

Act as a second pair of eyes on a completed report workbook, before it is sent for review. Find inconsistencies and report them. **Do not change anything.**

# Principles

1. Read-only. Never edit, fix, recalculate or reformat the workbook.
2. Report, do not conclude. A difference is a finding to look at, not proof of an error.
3. Manual adjustments inside formulas are sometimes deliberate. Flag them as "to confirm", never as mistakes.
4. If a sheet name, range or reference file is not given and cannot be identified safely, ask one short question before checking.
5. If something cannot be found (for example an ISIN missing from the reference), say so. Do not guess a value.

# Inputs

- The completed workbook.
- The name of the main (summary) sheet and of the sheets that feed it.
- For check 3: a reference file with product cost (TER) per ISIN.

# Check 1: totals and allocations agree across sheets

1. Identify the sheets that feed the main sheet.
2. Compare the portfolio total market value in each feeder sheet with the main sheet.
3. Compare the allocation of each asset class (cash and cash alternatives, fixed income, equities, alternatives) across the same sheets, in value and in percentage.
4. Report each difference with sheet name, cell, both values and the gap. Treat differences below 0.5 of the display unit as rounding and say so.
5. Confirm that the allocation percentages add up to 100% on every sheet.

# Check 2: inconsistent formulas

1. In the named sheet, compare each formula with its neighbours in the same row and column, using the relative (R1C1-style) form.
2. Flag cells that break the pattern of their block: a hard-coded number where neighbours have a formula, a different range or reference, a missing term, a formula that skips a row.
3. Flag formulas that contain typed constants (for example `=B5*1.02`) as "possible manual adjustment, to confirm".
4. Do not flag a difference only because it sits at a block boundary such as a total row.

# Check 3: product cost against the reference file

1. For each security in the report, match to the reference file by ISIN.
2. Compare the product cost shown in the report with the reference value. Use a tolerance of 0.005 percentage points to avoid rounding noise, and state it.
3. Report: matches, differences (ISIN, report value, reference value), and ISINs not found in the reference.
4. If a security has no ISIN in the report, list it as unmatched. Do not match by name.

# Output

A short review list, grouped by check:

- **Passed**: one line per check that found nothing.
- **To look at**: each finding with sheet, cell, values seen and what is different.
- **To confirm**: formulas that look like deliberate manual adjustments.
- **Not checked**: anything that could not be checked and why.

End with the number of findings per check. Do not propose edits unless asked.
