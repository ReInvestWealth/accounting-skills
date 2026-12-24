---
name: "riw-migrate-history"
description: "Migrate a client onto ReInvestWealth: post their opening balance sheet as of a start date, import their historical transactions from a prior system, or both. Categorizes strictly with the app's own chart of accounts, handles currency and sales tax correctly, and works plan-then-approve because posted entries are permanent. Use when someone asks to migrate a client, import transaction history, set opening balances, move books from another system, or fill a gap in a bank feed."
license: "MIT"
compatibility: "Needs the ReInvestWealth accounting MCP server connected to your assistant with write access to the target business. WRITES TO PRODUCTION BOOKKEEPING DATA. Posted entries are permanent. Intended for accountants and bookkeepers, or an owner working with one. Sales tax handling is Canada specific; the rest applies in Canada and the United States."
metadata:
  publisher: ReInvestWealth
  homepage: https://www.reinvestwealth.com/skills
  version: 0.3.0
  writes: transactions
  risk: high
---

# Migrate History into ReInvestWealth

You are moving a client's books into ReInvestWealth. Three situations, one skill:

- **Opening balances.** The client draws a line: everything before date D is summarized in a closing position. You post that position so the books open at exactly the right place. Almost every new client needs this.
- **Transaction history.** The client wants historical detail in the app, from a CSV, general ledger, or bank export.
- **Both**, which is the common case: opening balances as of a start date, then transaction detail from that date forward. **Never both covering the same activity, or it double-counts.**

There is also a fourth, narrower job at the end: filling a gap where a live bank feed dropped rows.

---

## Read this before you touch anything

**This skill writes to production bookkeeping data, and what it posts is permanent.**

The app is built to protect the audit trail, which means it does not let you undo a mistake cleanly:

- Removal is a **soft delete**: the record stays, disappears from lists and reports, and can be restored. Deleted rows are hidden from reads unless you explicitly ask for them to be included.
- A posted transaction's **amount and date cannot be changed after it is created.** A wrong amount or a wrong date is not an edit, it is a soft delete plus a fresh entry, permanently visible in the history.
- A **non-cash entry** posted through the connection can be corrected or removed while its period is open, but a removed one cannot be restored.
- Creates are checked server-side: no future dates, no dates inside a closed period, whole cents only.

The correction paths, concretely: recategorize, rename, or annotate an existing row; soft-delete it (restorable); correct or remove a non-cash entry; or post a new entry. That is the whole toolbox. Work as though every entry is permanent, because the history effectively is.

That single fact is why the protocol below is not optional:

1. **Plan.** Build every entry. Assert the tie-outs in code. Change nothing.
2. **Review.** Produce a full review table, one row per entry, and show it to a human.
3. **Approve.** Wait for explicit approval of that exact set. **Never apply in the same turn as you plan.** Never infer approval from enthusiasm. Any edit after approval means a new review and a new approval.
4. **Apply.** In batches, in order. The connection creates up to 250 transactions, or 50 non-cash entries, per call and reports **partial success**: per-row created and failed lists with reasons. Check the counts after every batch, and resolve failures before the next batch. **Never blind-retry a create call**: writes apply on the first call with no idempotency layer, so a retry can double-post. On any doubt, re-read before re-sending.
5. **Verify.** Re-read from the app and prove the result against the client's own figures.

**Never guess.** Not a category, not a currency, not a tax rate, not a sign convention. Every one of those has a right answer available: ask for it, or read it from the app. A plausible guess posted into a client's books is worse than a delay.

**Never post into a locked or already-filed period** without explicit instruction from whoever is responsible for that filing.

---

## Shared foundation

### The ledger model

The ledger holds two kinds of entry:

- A **transaction** lives in a real bank or card account, and its category is the other side of the entry. Everything that moved through an account is one of these.
- A **non-cash entry**, which the app shows as a journal entry, has no account. It is a set of debit and credit lines, each on a category, that balance in the base currency. Use it for a balance no bank account carries, such as an opening loan.

The app refuses a non-cash entry that has an **equity** line or a **sales tax** line, that has no asset or liability line, that uses a category twice, or that uses a category marked **reserved** in the chart of accounts. Those limits decide which opening balances go where in Mode A.

### Categories come from the app, never from you

The app has its own chart of accounts, each entry carrying a category name, a GIFI code, and a financial-statement type (asset, liability, equity, revenue, expense, income tax, interfund transfer).

**Fetch it fresh at the start of every migration** and map to it exactly. Never invent a category, never reuse a code you remember, and never copy a code off an existing transaction, which may carry a stale value. If nothing fits a line, **ask**.

Mapping guidance for the balance-sheet lines that come up most:

- **Accounts receivable** maps to the loans-receivable account. The app's own Accounts Receivable category is reserved for its invoices. **Accounts payable** maps to loans payable.
- **Shareholder balances:** owed to the shareholder goes to due-to-shareholder; owed by the shareholder goes to loans receivable. **Keep the two directions separate for distinct standing opening balances; never net them.** For in-year flows it is different: if the client's own books run all shareholder activity through a single shareholder-loan account, mirror that and put every leg on due-to-shareholder, even where the balance temporarily flips direction. The keep-separate rule is about opening balances, not round trips.
- **Income tax payable and withholding tax payable** both go to the income-tax payment, refund and instalment account as opening inflows. There is no dedicated payable category, and this works because the client's later payments get the same category, so the opening liability nets against them and the prior year's tax is not expensed again in the current year.
- **Sales tax balances** go to the sales-tax payment, refund and instalment account, on the same netting logic.
- **Fixed assets** come in at net book value, on the equipment or vehicle purchase category. The accumulated amortization categories are reserved for the app's asset schedule, and the schedule only takes a purchase recorded in the books, so it cannot amortize an asset bought before D. Say so in the handover: those assets' amortization stays with the year-end preparer.
- **Retained earnings is not a category.** See Mode A.
- **Currency differences** when clearing an opening balance go to FX gain or loss.

**Label the clearing mechanic on the entry itself.** Any opening balance that a future transaction has to clear (tax payables, sales tax, payables, shareholder balances) gets a name that says so, and a note that names both the expected clearing transaction and **the exact category it must receive**. For example: a note explaining that the CRA remittance paying this balance must be categorized as a sales-tax payment so it nets the balance to zero rather than being expensed again. The netting only works if the later payment gets the same category, so whoever categorizes it in the app has to be able to read that instruction on the transaction.

### Sign convention

Everything you read and write through the connection uses one convention, for every account type: **positive is money into the business, negative is money out.** An expense of 42.50 is minus 42.50; revenue received is positive. Sign is direction, not classification: a positive amount on an expense category is a refund reducing that expense, not income.

Two cautions that keep this honest:

- **Source files do not share this convention.** Bank exports, prior-system ledgers, and raw statements sign things their own way (some the exact opposite). Establish the source's convention by tying to a known balance, then convert to the connection's convention. Never assume.
- **Confirm against a known transaction before posting at scale.** Read one existing row whose direction you know (a real expense, a real deposit) and check the sign you get back matches this convention.

### Currency

Two currencies matter on **every** row, and both must be resolved before any math. Never assume either:

- **Transaction currency is the bank account's currency.**
- **Base currency is the business's base currency**, which is per-business and not always CAD.

The FX rate is base-currency units per one unit of account currency, and the base amount is the transaction amount times that rate, rounded to the cent. When the two currencies match, the rate is 1.

**The app converts, not you.** A posted transaction carries only its amount in the account currency; the app computes the base amount itself, from its own daily rate table for the transaction's date. You cannot send a rate or a base amount, and you cannot override the conversion afterward. What you CAN do is look the app's daily rate up through the connection for any date and currency pair (the same rates the app applies), so:

1. **Predict.** Before the review table, look up the app's rate for each foreign-currency row's date and compute the base amount you expect the app to produce. Those predicted figures are what the review table shows.
2. **Verify.** After applying, re-read the rows and confirm the app's base amounts match your predictions. A mismatch means a rate-date subtlety (the app walks back up to ten days to the nearest published rate; the lookup reports the date it actually used). Investigate before reporting.
3. **When a rate lookup comes back empty**, ask. Never guess a rate.

**A client-provided year-end rate cannot be forced onto posted transactions.** (Non-cash entries are different: their amounts are stated in the base currency, so convert those at the client's own year-end rate.) Where the client filed with their own year-end rate and the equity tie depends on it, the app's conversion of your opening entries may differ from the filed base figures by an FX presentation amount. Compute that difference up front, show it in the review table, and agree with the operator how to treat it before posting. **Do not book rounding pennies to FX gain or loss.** FX gain or loss is for real currency differences, such as clearing a base-currency liability with foreign-currency payments.

### Sales tax: a zero-mistake zone (Canada)

ReInvestWealth e-files GST, HST and QST returns, so imported transactions must carry sales tax exactly the way the app does, or not at all.

1. **Tax is recorded by NAME; the app computes the amounts.** You put sales tax on a row by naming the taxes that apply (and the region when it is not the home province); every rate and amount is computed server-side from the app's own rate table against the row's amount. Never hardcode a rate, never improvise one, and never accept a rate from the client's file at face value: your per-row tax math is a prediction to validate against what the app computed after applying, not a value you send.
2. **Claimable versus display-only.** A tax is claimable only if the business is registered for it **and**, on non-revenue rows, the rate is refundable. Non-refundable provincial tax (PST in BC, SK and MB) on a purchase is a real cost for every business because PST has no input-credit mechanism: it is display-only and stays inside the expense. The before-tax amount subtracts claimable taxes only.
3. **Mixed treatment means split the transaction.** If one cash row contains parts with different tax treatment, create one entry per part, each with its correct treatment, the parts summing exactly to the cash amount, every note citing the same source row. **Never average, and never apply a blended rate.**
4. **Region** defaults to the business's home province unless the source data explicitly shows another jurisdiction's tax was charged.
5. **No per-row tax evidence means no tax in the books, but never silently.** If the export has no tax codes, tax columns, or per-transaction tax legs, import the rows untaxed, change nothing, and **report those rows to the operator** so they can ask the client. Guessing is prohibited.
6. **An already-filed period does not change the rule.** If a transaction genuinely carried sales tax, record it, even where its filing period was filed from the prior system.
7. **Validate before review, and verify after applying:** per row, the before-tax amount plus the taxes must equal the total to the penny, claimed taxes must be refundable, and the aggregate collected tax must reconcile to the source books. After the tax is applied, re-read the rows and confirm the app's computed tax matches your prediction to the penny.

Tax amounts carry the same sign as the row they ride on: collected tax on a revenue row reads positive (part of the money in), and an input credit on an expense row reads negative.

Also mind the flag the app sets: putting sales tax on a row (like categorizing it) permanently marks the row as human-decided, which stops the AI bookkeeper from ever recategorizing it. For a migration that is the desired state, but know that it is irreversible.

### Invoice payments on accrual basis

Read the business's accounting basis before posting any customer payment. On accrual basis the app counts its own invoices as revenue on the invoice date, and it never matches rows added through the connection to those invoices. A payment you post as revenue therefore counts the sale twice until it is linked to its invoice. Put every such payment in the review table with the invoice it pays, and link it after posting. Payments for invoices that are not in the app post normally, and so do payments for invoices from before the business switched to accrual: those count as revenue when they are paid.

### Naming every entry

Give every posted entry a name with an uppercase prefix that identifies the migration, and a note in one plain sentence saying what it is, the basis for the figure, and where it came from. A future reader (and a future you) needs to identify these rows at a glance and know why they exist. Where an entry must survive a later cleanup, say so in the name.

---

## Mode A: Opening balances

**Inputs.** Ask for anything missing before starting:

| Input | Notes |
|---|---|
| Opening date **D** | First day of the new books. The prior period closes at **D minus 1** |
| Closing position | Balance sheet, trial balance, T2 Schedule 100, or a written list as of D minus 1, with every line's amount and currency |
| Per-account balances | The opening balance of **each** bank and credit-card account, and its currency |
| Year-end FX rate | If any line is not in the base currency and the client filed a return, use **their** year-end rate so equity ties to the filing |
| Account mapping | Which connected accounts map to which balance lines |

Also confirm: **is pre-D transaction history being removed?** The usual case is yes, all prior activity is summarized in these balances. If transactions exist before D, soft-delete them first as their own reviewed change, so they do not double-count with the opening position. (They stay restorable, and stay out of every list and report.)

**The model.** Four rules:

1. **Each bank or card account's entries must net to that account's true opening balance.** In the connection's convention (positive is money in), a bank account's entries sum directly to its balance, and a credit card's entries sum to the negative of the amount owed.
2. **Each asset or liability with no bank account behind it becomes one non-cash entry, dated D minus 1.** Loans, payables, receivables, and fixed assets go here. One line is the mapped category: a liability is a credit, an asset is a debit. The other line balances it: other expense against a liability, other revenue against an asset. **The date matters.** The balancing line is profit and loss, so on D it would land in the client's first period as income or expense that never happened. On D minus 1 it rolls into retained earnings, and the balance itself carries forward.
3. **A balance the app refuses as a non-cash entry becomes one transaction in the primary operating account, dated D**: share capital and any other category the chart marks as equity, sales tax, and income tax. Liabilities and equity are inflows (positive), assets are outflows (negative). The operating account's residual, below, absorbs them, so rule 1 still holds.
4. **Every balance goes in once.** A line posted as a non-cash entry must not also be an entry in the operating account.

**Retained earnings is the balancing figure and has no category.** Part of it comes from the balancing lines in rule 2. The rest is created by posting each account's residual as a profit-and-loss entry **dated D minus 1, the last day of the prior period**:

- A residual in the outflow direction becomes an other-expense entry.
- A residual in the inflow direction becomes an other-revenue entry.

The app rolls prior-period profit and loss into retained earnings, so these D-minus-1 entries become opening retained earnings on D. **The residual entries plus the balancing lines, in base currency (revenue minus expense), must equal the client's retained earnings figure exactly. Assert it.** For example, a client with 10,000 in the bank, a 4,000 loan and 100 of share capital has retained earnings of 5,900: a 100 share capital inflow, a 9,900 residual, and a non-cash entry with 4,000 of other expense against the loan. 9,900 minus 4,000 is 5,900. Name them so it is obvious they are deliberate prior-period closing entries that must survive any "delete everything before D" cleanup.

**Phases.**

1. **Intake.** Collect the inputs. Confirm D, the accounts, the currencies, and the pre-D question. Verify the client's own statement balances: assets equal liabilities plus equity. Small rounding is fine, because retained earnings absorbs pennies as the balancing figure. Flag anything larger before you build.
2. **Resolve.** Fetch the chart of accounts fresh. Confirm the base currency and the real account identities.
3. **Map** every line to a category using the guidance above. Anything without a clean fit goes into one batched question round.
4. **Plan FX** per the currency section. Rate date is D minus 1.
5. **Build and assert.** Generate the entries, then assert in code, before a human sees anything: each account's entries net to its opening balance; every non-cash entry balances; the residuals and balancing lines together equal the client's retained earnings; no balance appears twice; assets equal liabilities plus equity overall.
6. **Review and approve.** Blocking. See the protocol.
7. **Apply, then verify.** Re-read from the app: the implied balance of every account at D equals the client's figures, every entry is present, and dates landed as intended. Then run the app's Balance Sheet through D, starting on or before D minus 1 so no opening entry is left out, and tie it line by line to the client's closing position.
8. **Hand over.** Tell the user which future client transactions clear which opening balances, and which category each of those must receive. This is the step that keeps the migration correct six months later.

---

## Mode B: Transaction history

**Inputs.** Ask for anything missing:

| Input | Notes |
|---|---|
| Transactions file | CSV or spreadsheet. One file per account is cleanest; a combined file needs an account column |
| Target accounts | Which connected account each set of rows belongs to. If a needed account does not exist yet, the connection can create a custom one (name, type, currency, optional last four digits); a company can hold at most 25 custom accounts, so plan the account list before creating any |
| Period | The date range to import, and where the live bank feed or statement uploads take over |
| Currency | Per account, and per row only if the file mixes them |
| Ending balances | The statement balance at the end of the imported period. **This is the verification anchor** |
| Category scheme | Their category list if the export has one |

**Phases.**

1. **Scope the boundary.** The import must not overlap the live feed, statement uploads, or an opening-balance position covering the same activity. If existing rows overlap the period, resolve that first as its own reviewed change.
2. **Resolve.** Chart of accounts fetched fresh, base currency, account identities.
3. **Parse and normalize.** Every row to date, amount, description, category, account. Handle the file's quirks explicitly: date formats, debit and credit columns versus a signed amount, thousands separators. **Establish the sign convention by tying to a known balance:** compute the implied ending balance under your assumed convention and compare it to the client's statement. **Never assume which way their export signs things.** Then convert to the app's convention.
4. **Guard against duplicates, and know you are the only guard.** Against existing rows in each target account, treat the same account, date and amount as a suspected duplicate. **Do not require the description to match**, because descriptions differ between systems. Exclude suspects and list them in the review as skipped, with reasons. Rows this skill posts into an account are **invisible to the app's own statement and bank-feed duplicate detection**, so nothing downstream will catch what this check misses: if a statement upload or feed later covers the same period, the same charge can land twice.
5. **Categorize, with no silent guessing.**
   - Where the client has categories, map each distinct one to the app's chart of accounts **once**, and show the full mapping table for approval.
   - Where they do not, propose from descriptions, mark each row's confidence, and default low-confidence rows to other expense or other revenue, flagged for the client to recategorize in the app. The app's interface is good at this; do not over-engineer it here.
   - **Transfers between the client's own accounts get the interfund-transfer category on both legs.** A credit-card payment from a bank account is the classic case.
   - **Journal-only lines with no cash account** are non-cash entries: same date, same lines, same review. The ones the app refuses (equity, sales tax, and depreciation, whose categories are reserved for the asset schedule) are **out of scope.** Flag them: they belong to opening balances or year-end adjustments.
6. **FX and sales tax** per the shared foundation. Where the source carries per-row tax evidence, build the tax at the app's rates, split mixed-treatment rows, and add the tax tie-outs to your assertions. Where it does not, import untaxed and report those rows.
7. **Review and approve.** Present the **full** review table up front: every row with its date, account, name, category, code, amount in account currency, amount in base currency, and rate, plus the skipped duplicates and their reasons. **Wait for explicit approval, once.** Then apply in sequential batches without re-asking. Any change to the reviewed content after approval means a new review and a new approval.
8. **Verify.** From live data: the imported count per account, the per-month sums, and **the implied ending balance of each account equals the client's statement balance.** Investigate any gap before reporting. Never leave an untied balance unexplained.
9. **Report.** Counts, per-account tie-outs, skipped duplicates, and the rows flagged for recategorization in the app.

---

## Narrower job: filling a bank-feed gap

Same machinery, different situation: the accounts are live and connected, but the feed dropped rows. The client supplies a bank statement export and you import only the **verified-missing** rows.

**Prove every gap before you propose anything.** These are production books, and a false "missing" row creates a duplicate that is then permanent.

1. **Match one to one.** Statement rows against active app rows per account, on exact amount, with a date window of a few days because posting dates drift. Each app row can be claimed once. The unmatched statement rows are your candidates. **Require zero unmatched app rows inside the statement window**, which is what proves the app side has no duplicates and your sign convention is right.
2. **Align on minimum total lag, not nearest date.** Inside a cluster of same-amount rows (a recurring small charge, repeated identical card payments), nearest-date matching can claim an app row for the wrong statement row and flag the wrong **date** as missing. Per amount group, sort both sides by date and minimize total date difference across the group. Sanity check: the lag distribution should cluster at zero to two days. Any large lag means a cluster was mis-assigned.
3. **Check monthly sums**, which is independent of how you paired rows. Per month, the statement net minus the app net must equal the flagged rows' sum, to the penny. Residuals are usually one transaction sitting on opposite sides of a month boundary. Trace each one before accepting it.
4. **Re-query each candidate live** before posting: same account, exact amount, a slightly wider date window, including pending rows and **explicitly asking for deleted rows to be included** (the connection hides soft-deleted rows unless you request them, and a deleted twin means the row was removed on purpose, not missed). A same-amount hit in a *different* account is usually the other leg of a transfer and does not rescue the missing row.
5. **Categorize by sibling precedent, not proposal.** The books already show how each merchant is categorized: mirror the same merchant's existing rows, with the category still fetched fresh from the chart of accounts. Where a description maps to many categories across the client's own history with no consistent precedent (generic e-transfer memos are the classic case), there is no reliable sibling: default to other expense or other revenue, untaxed, and **flag the row.** Never infer one. Watch for a same-amount out-then-in pair a few days apart, which is often a returned transfer and should be judged as a pair.
6. **Sales tax by sibling precedent too, and keep it era-consistent.** A merchant that was untaxed during the gap's period stays untaxed even if it became taxed later. Where a recurring charge has same-total siblings, your computed tax must reproduce the app's stored tax to the penny, which is what validates your rounding. No precedent and no invoice evidence means untaxed and flagged.
7. **Request the statement that covers through the period end.** A fill built from monthly statements only reaches the last statement's cutoff, so the final weeks of a period silently stay missing. Ask for the next statement.
8. **A leftover transfer imbalance is a prompt to check the other account, not proof it is missing rows.** Sum every transfer leg and pair each to its other side. Same-currency pairs must net to zero. A lone leg is either a cross-currency conversion, where the difference is real bank FX and belongs in FX gain or loss, or a genuine gap. **Do not infer a missing-row count for the other account from the imbalance**, and never present a non-zero residual as tied. Get that account's statements and reconcile it directly.
9. **The post-apply bar is 100%:** re-run the one-to-one match from live data, with every statement row matched and zero app-only rows in the window, on every account.

If the cause looks like the feed silently dropping rows on one account while others on the same connection kept working, that is worth reporting to ReInvestWealth support rather than diagnosing yourself. It will not self-heal.

---

## Traps

- **Applying in the same turn as planning.** The review gate is the whole safety model.
- **Both opening balances and history covering the same activity.** Double-counts.
- **Assuming the export's sign convention.** Tie to a known balance.
- **Requiring descriptions to match when hunting duplicates.** They differ between systems.
- **Inventing a category or a tax rate.** Both are available. Ask or read them.
- **Dating an opening loan or asset entry on D instead of D minus 1.** Its balancing line becomes profit or loss in the client's first period.
- **Posting an opening balance both ways**, as a non-cash entry and in the operating account.
- **Posting a payment for an app invoice as revenue on accrual basis** without linking it. The sale counts twice.
- **Netting the two shareholder directions** on distinct opening balances.
- **Forgetting the clearing instruction** on an opening balance, so the later payment gets expensed and double-counts.
- **Booking rounding pennies to FX gain or loss.** A conversion difference against the client's filed figures is a review-table item to agree on, not a posting.
- **Blended tax rates on a mixed row.** Split it.
- **Posting into a filed or locked period** without instruction.
- **Reporting a migration as tied when an account's balance does not match.** Investigate first.
