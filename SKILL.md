---
name: financial-statement-analysis
description: Generate the user's fixed-format 财务报表分析 Excel from audit reports, financial statements, quarterly reports, Word single-client introductions, PDFs, XLS/XLSX files, or scanned report images. Use when the user asks for 财务报表分析表, 财报数据分析, 资金需求测算, or asks to update this recurring financial analysis template.
---

# 财务报表分析

Use the user's fixed template unless the user explicitly supplies another one:

`/Users/eneriosmac/Documents/File/2026-05/财报数据分析2026.05.12-2.xlsx`

The output workbook must preserve the template's two-sheet structure:

- `连续三年主要财务数据+前三大项分析`
- `资金需求测算`

## Source Extraction

- Read all provided source files before deciding a value is missing.
- For DOCX files converted from Word/PDF, inspect raw `word/document.xml` when normal paragraph/table extraction misses a financial table; financial tables may be embedded in text boxes and appear as one long concatenated paragraph.
- For scanned PDFs, render relevant pages and visually/OCR extract the financial statements.
- Use audited annual reports over unaudited summaries when both are available for the same annual period.
- Use the latest quarterly report only for the added quarter column and latest-period analysis, not as a replacement for a complete annual year in Sheet2.

## Subagent-Driven Execution

For multi-source tasks, drive execution with subagents when available:

- Main agent is the controller: read this skill, identify periods, assign tasks, integrate outputs, and perform final workbook validation.
- Dispatch a source-extraction subagent for each independent source group when there are multiple companies, multiple PDFs/XLS/DOCX groups, or scanned/complex files.
- Each extraction subagent must return a structured table by period and item, with source file/page/sheet evidence and uncertainty notes; it must not edit the final workbook.
- Dispatch one workbook-builder subagent only after extraction outputs are reconciled. It writes Sheet1 values, preserves formulas/styles, adds quarter column `E` when needed, and saves the workbook.
- Dispatch a reviewer subagent after workbook generation. It verifies period alignment, formulas, Q/R preservation, bold rows, quarter formatting, `资产负债率`, and layout/pivot residue.
- If reviewer finds material issues, dispatch a fix subagent with the full finding list, then re-review before delivery.
- Do not parallelize subagents that edit the same workbook. Parallelize extraction only; serialize workbook build, fix, and review steps.

## Period Handling

- Sheet1 columns `B:D` are the latest three complete annual periods.
- If a later quarterly report exists, add it in column `E`; format the header as plain text `YYYY年MM`, for example `2026年03`. Do not allow Excel/LibreOffice to save it as rich text split across separate western/CJK font runs, because some viewers render the font boundary like an extra hyphen.
- When annual periods plus a quarter are `2023年 / 2024年 / 2025年 / 2026年03`, Sheet2 must use `2024年` and `2025年`, not the quarter.

## Sheet1 Rules

- Amounts in source yuan are divided by 10,000 and truncated toward zero to integer 万元.
- Source values already in 万元 are written directly as integer 万元.
- Fill truly missing required values with `0`, but only after checking all sources, including raw DOCX XML and PDF images.
- Add or update `资产负债率` as `总负债 / 总资产`, displayed as `0.00%`; write the numeric ratio value, not text.
- Use `营业总成本` for `销售成本`. If there is no explicit total, sum `营业成本 + 税金及附加 + 销售费用 + 管理费用 + 研发费用 + 财务费用`.
- For a quarter column in `E`, copy column `D` formatting, width, borders, alignment, and number formats.
- In the Sheet1 main table (`A:E`), only the rows `总资产`, `总负债`, `销售收入`, and `净利润` should be bold, including both the item labels in column `A` and their corresponding data in columns `B:E`. Other financial-item labels and data cells should not be bold.

## Sheet1 Right-Side Analysis

- Do not use pivot tables. Remove any `Row Labels`, `Grand Total`, or pivot residue.
- Keep column `F` blank as spacer.
- Asset-side summary uses `G:I`.
- Keep column `J` blank as spacer.
- Liability-side summary uses `K:M`.
- Growth ratio uses `N`.
- Rank the top three asset and liability items using the latest period; compare against the immediately previous period in Sheet1.

## Sheet2 资金需求测算

- Sheet2 must use the latest two complete annual periods only.
- Sheet2 must remain formula-driven like the original template. Do not replace Sheet2 formula cells with static values unless the user explicitly requests it.
- Changing Sheet2 year headers is not enough. Every Sheet2 cell that corresponds to a financial item for those years must contain a formula referencing the matching Sheet1 annual columns.
- For example, if Sheet1 is `2023年 / 2024年 / 2025年 / 2026年03`, then Sheet2 headers such as `C1/G1/M1` must be `2024年`, headers such as `D1/H1/N1` must be `2025年`; corresponding formulas must reference Sheet1's `C` column for 2024 and `D` column for 2025.
- Never leave Sheet2 values inherited from the template when their headers have been changed.
- Preserve the Q/R column formulas for turnover, operating capital, self-owned funds, existing loans, and additional working-capital loan amount. Update their precedents only when the year/data columns change.
- When a Q/R formula can divide by zero because the source balance is zero, keep it formula-driven but wrap it with `IFERROR(...,0)` so the sheet displays a value instead of `#DIV/0!`.
- Set the workbook calculation mode to automatic and full recalculation on open/save so Sheet2 formulas immediately reflect Sheet1 after the file is opened.
- After generation, verify at least one known balance-sheet row formula, one profit row formula, and one Q/R calculated formula against the matching Sheet1 annual data.

## Validation

Before delivering the workbook:

- Verify Sheet1 headers, Sheet2 headers, and Sheet2 values align with the chosen periods.
- Verify Sheet2 uses formulas that reference Sheet1, and verify Q/R calculation formulas were not deleted.
- Verify the quarter column format matches the previous annual column.
- Verify `资产负债率` equals `总负债 / 总资产`.
- Verify no pivot table residue remains on Sheet1.
- Render or inspect both sheets when layout or overlap issues are possible.
