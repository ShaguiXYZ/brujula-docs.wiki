# Personal finances

[Home](Home) · **English** · [Español](Finanzas-personales)

## Read account activity first

The dashboard's **Personal finances** tab starts with cash inflows, cash outflows and net cash flow for the selected period.

Switch between **Overview**, **Market** and **Personal finances** using the tabs. When a tab is focused, use the arrow keys, Home or End to change the selection.

**Net cash flow is not personal savings.** It also includes securities purchases/sales, deposits and withdrawals.

Choose **Period** to change the account activity shown. By default, activity starts with the current calendar month through today. Its selection is separate from transaction filters; the displayed dates describe the period used by this view. Market comparisons and portfolio-history charts keep their own period controls.

Use **Filter by label** to choose one or more existing labels from the suggestions; you can type comma-separated terms. Use the arrow keys and Enter to choose a suggestion. Each selection appears as a filter you can remove independently. You can also include **Unlabelled**. Selecting several labels includes transactions matching any of them, counting each transaction once in totals. With no labels selected, all recorded activity in the period is included. Inflows and outflows include transactions before a cash close as well as those after it; each transaction uses its account's gross/net convention at that date.

**Total calculated cash at each month end** always shows the whole portfolio, not a label subtotal. Its scope is stated immediately above the chart: label filters change inflows, outflows and net flow, not the balance line. Each account uses its latest closing balance at that point and subsequent transactions; without a close, its opening balance is an estimated EUR 0. The current month's point runs through the displayed end date, not a future month end.

If labels cannot be loaded, filtered flows and the label breakdown are unavailable rather than shown as zero. Use **Retry in Transactions** to open the label-loading retry. Remove the selected filters to see unfiltered activity while resolving the label error. If cash data cannot be loaded, activity totals and charts remain unavailable; the selected period's dates still apply.

Open **View transactions by label**, then **Choose labels** to compare only the labels you need. All are selected by default, including **Unlabelled** when applicable. The scale adjusts to the visible labels; this selection does not change totals or other charts and lasts only for the session. Choose **Show all** to restore them. When there are many labels, load more rows; a transaction with multiple labels appears under each, so their amounts must not be added together. This view shows **outflows** only, largest first, with each label's share and its change versus the previous period of equal length. **View in Transactions** opens the list with that period and label applied; there, under **Period analysis**, you can sort the breakdown by volume, net flow, transaction count or name.

## Correct available cash

Owners and editors can choose **Edit balance** on the **Available cash** card, enter the actual balance in EUR and save. If the portfolio combines accounts, first choose the account and enter its balance, not the combined total. An unchanged amount creates no record.

Saving a changed amount records a close for today, including transactions through today. It keeps that account's existing gross/net amount convention (gross by default), leaves transactions untouched and preserves earlier closes in the cash log. Use **Reconcile cash** for an earlier closing date or to change the convention. If a save cannot be confirmed, reload cash and check the log before retrying.

## Classify with labels

The economic class belongs to the label, not to each transaction. In **Preferences → Labels**, give each label a class: consumption, income, investment, investment income or own transfer. Every transaction with that label is then classified the same way, in every portfolio. Cash direction always comes from the transaction itself, so a refund labelled as consumption still reduces spending.

Without an economic class, a label is neutral for the personal analysis. Spending limits still count its outgoing payments, because the label already states what the payment was for.

If one transaction has labels with different classes, for example *groceries* (consumption) and *broker* (own transfer), it is in **conflict**: it does not count in the analysis or in any limit until you resolve it. Prefer one class per transaction: keep classes on the labels that describe purpose and leave descriptive labels without a class. When a transaction genuinely needs different treatment, add an exception.

## Read the optional personal analysis

Open **Personal analysis · optional** to see recorded income, consumption and their **recorded surplus** for the selected period.

| Figure | Meaning |
| --- | --- |
| Recorded surplus | Recorded income minus classified consumption. |
| Net investments | Investment purchases minus sales, separate from consumption. |
| Coverage | Classification of available records, not proof that all household accounts were imported. |

The analysis also shows investment income and own transfers, and how many transactions in the period have no economic class. Own transfers do not inflate income or consumption. Missing or ambiguous data produces partial or unavailable figures rather than zeros. Personal amounts remain recorded EUR even if the investment display currency changes.

## Resolve conflicts with exceptions

**Exceptions** lists label conflicts first, then the exceptions you have saved. For each transaction, choose its economic class and cash direction and select **Save exception**; choose **Exclude from the analysis** to leave it out. **Remove exception** returns the transaction to its label classes. Exceptions take priority over label classes and never change transactions or labels.
## Set monthly spending limits by label

1. Create the label in **Preferences → Labels** and assign it to the relevant transactions.
2. Open **Personal finances**, expand **Spending limits by label** (collapsed by default; Brújula remembers whether you left it open during the session) and select the current calendar month.
3. Each progress card for the current month has **Edit**, **Fix** and **Remove**. To add a limit or change an amount, use **Add or change a limit** below the cards: choose a saved label, enter a positive monthly limit in recorded EUR, and save. Saving a label that already has a limit replaces its amount. **Edit** on a card loads its values into this form. Changes apply to the current month immediately.
4. To recalculate the current month automatically, use **Recalculate this month's limits**:
   - **Calculate this month's limits** averages each active label's effective limits over the six complete months before the current month. Carried-forward limits count; months without an applicable limit for that label do not. A label with no limit history receives a spending estimate instead, so a label you removed can return if it still has spending.
   - **Estimate this month from spending** sets each label's limit to its average monthly consumption over those six months. Months without spending count as EUR 0, spreading occasional expenses, but only from the month of your first recorded movement; months with partial or unavailable data are excluded. Labels without data keep their limit.

   Results are rounded to cents and replace the current month's limits immediately: every limit that is not fixed is updated, missing labels are added, and fixed limits keep their amount.
5. Use **Fix** to keep a limit unchanged by automatic calculations, or **Unfix** to allow later calculations to update it. You can still edit a fixed limit's amount manually.

You only manage the current month. Following months inherit its limits, together with their fixed state, until you change them again, so there is no separate plan for next month. The limits shown for any month are the plan carried forward from the latest earlier month with a saved plan. Past months are read-only. The summary covers only the final month in the selected range, through its displayed end date. It counts consumption assigned to each label, and also labelled payments that have no classification yet: adding a label to an outgoing payment already states what it was for. Refunds classified as consumption reduce the amount; investments, transfers, other explicit classifications and unclassified incoming money are excluded. A month counts as partial only when a labelled transaction has no calculable cash amount. Transactions in label conflict are left out until you resolve them, without making the month partial. In a linked portfolio, label classes apply as everywhere else and exceptions saved in a source portfolio are reused; exceptions saved in the linked portfolio take precedence and source preferences are never changed. Dashboard label filters do not change these calculations. If one transaction has several labels, it counts toward each matching limit, so those amounts overlap and must not be added together. The overview counts limits within or over budget and separates partial or unavailable actuals. Each card shows spending against its limit, the percentage used and the remaining amount or overspend. Average, **From spending** and fixed badges identify how a limit was determined. Partial or unavailable actuals are identified rather than shown as zero.

Label plans are stored with the active portfolio and remain private to the user. Hosted mode stores them in the user's account; local mode stores them in the local database. Brújula JSON version 11 and later backups include monthly history, fixed states and average provenance, and encrypted local Drive database snapshots include local plans. Version 10 backups remain importable; their limits have no fixed or average metadata. Version 9 backups also remain importable: their flat limits seed the current month and next month, without inventing earlier history. Earlier JSON backup versions do not contain label limits. Restoring a version 10 or later JSON backup replaces the months it contains and leaves other saved months unchanged. Renaming or deleting a label updates current and future plans, but leaves past-month history unchanged.

## Protect your preferences

Exceptions are private to the current browser, user and portfolio. They are not automatically synchronized or included in portfolio backups; export their file with **Export exceptions** before changing device or restoring. Label economic classes are private to your user and shared across your portfolios; they are included in Brújula JSON version 12 backups. Monthly limits by label are portfolio data and are included in supported Brújula backups.

Exact-name rules, category budgets, recurring payments and period comparisons were retired: label classes and spending limits by label replace them. Previous transaction classifications are kept as exceptions.
**Related:** [Portfolio combinations](Portfolios) · [Privacy & backups](Privacy-and-backups)
