# Personal finances

[Home](Home) · **English** · [Español](Finanzas-personales)

## Read account activity first

The dashboard's **Personal finances** tab starts with cash inflows, cash outflows and net cash flow for the selected period.

Switch between **Overview**, **Market** and **Personal finances** using the tabs. When a tab is focused, use the arrow keys, Home or End to change the selection.

**Net cash flow is not personal savings.** It also includes securities purchases/sales, deposits and withdrawals.

Choose **Period** to change the account activity shown. Its selection is separate from transaction filters; the displayed dates describe the period used by this view.

Use **Filter by label** to select matching transactions, or include **Unlabelled**. Selecting several labels includes transactions matching any of them, counting each transaction once in totals. With no labels selected, all recorded activity in the period is included. Inflows and outflows include transactions before a cash close as well as those after it; each transaction uses its account's gross/net convention at that date.

**Total calculated cash at each month end** always shows the whole portfolio, not a label subtotal. Its scope is stated immediately above the chart: label filters change inflows, outflows and net flow, not the balance line. Each account uses its latest closing balance at that point and subsequent transactions; without a close, its opening balance is an estimated EUR 0. The current month's point runs through the displayed end date, not a future month end.

If labels cannot be loaded, filtered flows and the label breakdown are unavailable rather than shown as zero. Use **Retry in Transactions** to open the label-loading retry. Remove the selected filters to see unfiltered activity while resolving the label error. If cash data cannot be loaded, activity totals and charts remain unavailable; the selected period's dates still apply.

Open **View transactions by label**, then **Choose labels** to compare only the labels you need. All are selected by default, including **Unlabelled** when applicable. The scale adjusts to the visible labels; this selection does not change totals or other charts and lasts only for the session. Choose **Show all** to restore them. When there are many labels, load more rows; a transaction with multiple labels appears under each, so their amounts must not be added together. This view shows **outflows** only, largest first, with each label's share and its change versus the previous period of equal length. **View in Transactions** opens the list with that period and label applied; there, under **Period analysis**, you can sort the breakdown by volume, net flow, transaction count or name.

## Correct available cash

Owners and editors can choose **Edit balance** on the **Available cash** card, enter the actual balance in EUR and save. If the portfolio combines accounts, first choose the account and enter its balance, not the combined total. An unchanged amount creates no record.

Saving a changed amount records a close for today, including transactions through today. It keeps that account's existing gross/net amount convention (gross by default), leaves transactions untouched and preserves earlier closes in the cash log. Use **Reconcile cash** for an earlier closing date or to change the convention. If a save cannot be confirmed, reload cash and check the log before retrying.

## Use the optional personal view

Open **Personal economy · optional** when you want to classify recorded activity.

1. Select the intended portfolio, period and label filters.
2. Confirm one primary category per transaction: income, consumption, investment, investment income or own transfer.
3. Resolve unknown cash directions rather than guessing from transaction names.
4. Review recorded income, consumption and their **recorded surplus**.

| Figure | Meaning |
| --- | --- |
| Recorded surplus | Recorded income minus classified consumption. |
| Net investment flows | Investment cash activity, separate from consumption. |
| Coverage | Classification of available records, not proof that all household accounts were imported. |

Own transfers should not inflate personal income or consumption. Missing or ambiguous data can produce partial or unavailable figures. Personal amounts remain recorded EUR even if investment display currency changes.

## Budgets and recurring payments

Monthly budgets use the selected range's final month; a multi-month selection does not multiply the monthly limit. Confirm recurring entries separately before they appear in the calendar.

Choose **Calendar month** to review planned payments for a specific month; this does not change the account activity period.

A recurring entry is a planning estimate: **Brújula does not schedule bank payments**.

## Protect your preferences

Classifications, rules, budgets and recurring entries are private to the current browser, user and portfolio. They are not automatically synchronized or included in transaction backups. Export their separate preference file before changing device or restoring.

**Related:** [Portfolio combinations](Portfolios) · [Privacy & backups](Privacy-and-backups)
