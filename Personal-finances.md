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

## Use the optional personal view

Open **Personal economy · optional** when you want to classify recorded activity.

1. Select the intended portfolio, period and label filters.
2. Confirm one primary category per transaction: income, consumption, investment, investment income or own transfer.
3. Resolve unknown cash directions rather than guessing from transaction names.
4. Review recorded income, consumption and their **recorded surplus**.

In the transaction review, search names or transaction IDs. Separate terms with commas to include matches for any term; a single-term search is unchanged.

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

## Set monthly spending limits by label

1. Create the label in **Preferences → Labels** and assign it to the relevant transactions.
2. Open **Personal finances → Spending limits by label** and select the current calendar month.
3. Under **Plan limits for next month**, choose a saved label, enter a positive monthly limit in recorded EUR, and save. Use **Edit** or **Remove** to change next month's plan. The visual alert is informational; it does not block transactions. Each portfolio has its own limits.

The limits shown for a month are the plan carried forward from the latest earlier month with a saved plan. A change made during the current month takes effect next month; unchanged limits carry forward automatically. Past months are read-only. The summary covers only the final month in the selected range, through its displayed end date. It counts classified consumption assigned to each label; refunds reduce the amount, while investments, transfers and unclassified transactions are excluded. Dashboard label filters do not change these calculations. If one transaction has several labels, it counts toward each matching limit, so those amounts overlap and must not be added together. Progress bars show usage, with a warning when a limit is exceeded. Partial or unavailable actuals are identified rather than shown as zero.

These limits are separate from the category budgets below, which remain private browser preferences. Label plans are stored with the active portfolio and remain private to the user. Hosted mode stores them in the user's account; local mode stores them in the local database. Brújula JSON version 10 backups include the monthly history, and encrypted local Drive database snapshots include the local plans. Version 9 backups remain importable: their flat limits seed the current month and next month, without inventing earlier history. Earlier JSON backup versions do not contain label limits. Restoring a version 10 JSON backup replaces the months it contains and leaves other saved months unchanged. Renaming or deleting a label updates current and future plans, but leaves past-month history unchanged.

## Protect your preferences

Classifications, rules, category budgets and recurring entries are private to the current browser, user and portfolio. They are not automatically synchronized or included in portfolio backups. Export their separate preference file before changing device or restoring. Monthly limits by label are portfolio data, not browser preferences; they are included in supported Brújula backups.

**Related:** [Portfolio combinations](Portfolios) · [Privacy & backups](Privacy-and-backups)
