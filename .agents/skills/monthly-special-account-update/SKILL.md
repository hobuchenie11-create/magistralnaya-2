---
name: monthly-special-account-update
description: Use when preparing or updating monthly special-account figures for the Domoved contributions page, including its month history and infographic.
---

# Monthly special-account page update

Use this workflow for the public special-account summary at `vznosy/schet/` in the `magistralnaya-2` site repository.

## Source and page structure

- Treat the current approved workbook and its verified monthly ledger as the source of truth. Confirm the exact workbook path and reporting month before reading values.
- The site reads monthly records from the `months` array in `data.js`. A single record feeds both the history table and the selected-month infographic/card. Do not separately hard-code figures in `vznosy/schet/index.html` or the announcement renderer unless the page implementation has changed.
- Do not copy resident names, apartment-level payments, account statements, or other private records into the site repository.

## Calculate the calendar-month snapshot

For a closed month, use calendar-period totals and the last calendar day as the reporting date:

- `paid`: contributions credited during that calendar month only, excluding bank interest.
- `interest`: bank interest credited during that calendar month only.
- `spent`: include only when there were expenses; do not add a zero expense card.
- `balance`: opening calendar balance + that month’s contributions + that month’s interest − that month’s expenses. Use the workbook’s approved month-end balance calculation, not the bank statement’s later actual balance if it includes next-month receipts.
- `balanceDate`: last calendar day of the reporting month (`YYYY-MM-DD`).
- `debt`: sum positive unpaid balances for individual apartments at the end of the month. Do not offset one apartment’s debt with another apartment’s overpayment. Preserve each month’s snapshot.

If the workbook’s verified values do not reconcile, a required input is missing, or the formula/period mapping is unclear, stop and describe the discrepancy. Never infer or silently replace a financial value.

## Prepare, verify, and obtain approval

1. Read the current `data.js`, target page, repository instructions, and git status before editing.
2. Add exactly one new month record in chronological order, or correct only the month the user explicitly identified. Keep monetary values numeric with a decimal point. Include `paid`, `interest`, `balance`, `balanceDate`, and `debt`; include expense fields only when applicable.
3. Check that the month-end balance reconciles to the preceding month and that the apartment debt calculation matches the approved ledger logic. Compare all displayed fields with the workbook.
4. Preview the page or inspect its rendering so the new month is visible both in the infographic and the history table. Confirm explanatory copy still distinguishes calendar-month website balances from actual statement-date balances in receipts.
5. Present the concrete draft values, date, and preview or changed file to the user. **Do not commit, push, publish, deploy, or otherwise make the page public until the user has reviewed those exact values and explicitly approved publication.** A request to prepare or update the draft is not approval to publish.
6. If the user requests changes, revise the draft and repeat reconciliation and review. After explicit approval, publish only the approved change, then verify the live page.

## Data record example

```js
{
  period: "2026-11",
  paid: 62052.42,
  interest: 1216.27,
  balance: 380783.85,
  balanceDate: "2026-11-30",
  debt: 468230.53
}
```

Use the example only to understand the field shape; always verify the values against the current approved workbook before inserting or changing a record.
