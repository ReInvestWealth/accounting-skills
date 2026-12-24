# ReInvestWealth

Accounting skills for books kept in [ReInvestWealth](https://www.reinvestwealth.com), built by CPAs. The plugin includes the ReInvestWealth connector: after installing, connect it and sign in to ReInvestWealth.

To install it in Claude Code:

```
/plugin marketplace add ReInvestWealth/accounting-skills
/plugin install reinvestwealth-accounting@reinvestwealth
```

## What the connector can do in your name

The connector works in the ReInvestWealth businesses you connect. Besides reading your books, its tools can:

- **Send email.** Email an invoice or a paid receipt to the customer address saved on that invoice. File a support ticket with the ReInvestWealth team, sent from your business's email on file. Neither can be recalled.
- **Send a bank import log to ReInvestWealth.** At the end of a bank import, it reports how the run went, the bank's web address, and what had changed on the bank's website. The log never includes transactions, balances, or account numbers. The skills in this plugin do not import from banks.
- **Delete.** Cash transactions can be deleted and later restored. Receipts and their files are deleted for good. It can also delete assets with the entries they booked, non-cash entries, tags, and automation rules, and remove accounts that were added for statements (their transactions are kept).
- **Create and change records.** Add and edit cash and non-cash transactions, including their category, sales tax, and tags. Edit receipts and attach them to transactions. Add and edit assets, tags, and saved invoice customers and items. Add automation rules and bank accounts for statements. Create invoices, mark them open, paid, or void, link payments to them, and write off what is left. Set when the business started, and update what the AI Bookkeeper knows about it.
- **Take payments on invoices.** An invoice can include a link for your customer to pay you online, if you have set up online payments. The connector cannot pay anyone, move money between accounts, or issue refunds.
- **Change who can send in receipts.** Turn receipt email forwarding on or off, and add or remove the email addresses allowed to send receipts to your business. It cannot add or remove team members or change their permissions.

It does not publish anything publicly, and it does not file tax returns. The connector instructs the assistant to get your yes before it changes your books or settings, emails anyone, files a ticket, or deletes anything. The bank import log is the one thing sent without asking.

## The skills

| Skill | What it does | Writes to your books |
|---|---|---|
| `riw-catch-and-correct` | Catches the mistakes that skew the numbers (duplicates, miscoded transfers, refunds, shareholder movements, loan payments, FX discrepancies, invoice payments counted twice, sales tax errors), pulls receipts and confirmations from connected email, file storage, or calendar as evidence, grades what it finds, and corrects approved items. The scan itself is read-only | **On approval** |
| `riw-monday-brief` | One page for Monday morning: cash position, last week's sales and spending, invoices waiting to be paid, and the three things worth doing this week | No |
| `riw-monthly-health-check` | The owner's month in review: the month against the months before it, cash and runway, receivables, what changed in spending, and whether the books are clean enough to trust. One page, graded | No |
| `riw-cash-flow-forecast` | Cash outlook at three horizons: 90 days week by week, or one or two years month by month, from open invoices, recurring costs, and known tax dates. Names the low point, which is what answers "can I make payroll" | No |
| `riw-financing-package` | The short package a lender asks for: twelve months of income and expenses, a balance sheet, cash position, and receivables, labelled management-prepared and ready to attach to an application | No |
| `riw-prepare-financials-ca` | Canadian year-end: Income Statement and Balance Sheet mapped to GIFI, CCA schedule, working papers, and a GIFI import file for the T2 preparer. Ends by posting the approved year-end adjustments (accruals, reclasses, and CCA where the app's own calculation matches) into the books | **On approval** |
| `riw-prepare-financials-us` | US year-end: Income Statement and Balance Sheet on the income tax basis, depreciation schedule, working papers, and a return mapping file for the 1120 or 1120-S preparer. Ends by posting the approved year-end adjustments (accruals, reclasses, and depreciation where the app's own calculation matches) into the books | **On approval** |
| `riw-monthly-review-email` | The monthly client review: a short three-page report plus a draft email, for a bookkeeper to send instead of the monthly call | No |
| `riw-ar-ap-recon` | Working AR and AP on cash or accrual basis: uses the app's own receivables where it books them, accrues the open invoices and bills it does not, ages everything in a workbook the accountant reviews, matches the payments, and books the entries. Plan, review, approve, apply | **Yes** |
| `riw-migrate-history` | Move a client's history into ReInvestWealth: opening balances, historical transactions, or both. Plan, review, approve, apply | **Yes** |

Skills that write show you what they will change and wait for your approval first. Output is for you or your accountant to review, and nothing here is accounting, tax, or financial advice.
