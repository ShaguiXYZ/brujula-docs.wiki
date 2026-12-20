# Personal finances

[Home](Home) · **English** · [Español](Finanzas-personales)

## Read account activity and cash outlook

The dashboard's **Personal finances** tab starts with recorded cash inflows, outflows and net cash flow for the selected period. Below it, **Spending limits by label**, **Spending by label** and **Personal analysis**, including **Exceptions**, are grouped together. **Cash outlook · Next 30/90 days** follows independently of the filters. Expand a heading to open its section. For assets, debts and the broader balance, see [Net worth](Wealth).

**Analysis period** controls activity, spending by label and personal analysis. Monthly limits track the final month of that interval; automatic calculations identify their target month and separate historical base. The future outlook starts today. Each section states its own dates rather than applying a historical filter to future estimates.

Switch between **Overview**, **Net worth**, **Market**, **Personal finances** and **Monthly planner** using the tabs. When a tab is focused, use the arrow keys, Home or End to change the selection.

When first opening Personal finances or the planner, an indicator shows that the section is loading. If it cannot load, you can retry in the same tab.

Personal-analysis totals, label spending, comparisons and the planner use the active portfolio currency. Original transaction amounts are used directly when currencies match; other movements convert at their dates before totals or averages are calculated. Cash is reconstructed by account/currency and valued at each displayed balance date. Changes between valued balances may include FX effects. Missing data or necessary rates remain explicit.

Limits and planned items keep their entered amount and currency. Display conversion does not rewrite a saved USD limit when another portfolio uses EUR; comparisons convert both sides consistently. An unavailable conversion is not treated as zero spending or an unused limit.

Expand **Cash outlook · Next 30/90 days** and add a planned payment or receipt to see estimated cash after those items over 30 and 90 days. It includes all planned items for the active portfolio and is independent of the selected activity period and label filters. Monthly items retain their selected day, adjusted to the last day of shorter months. Items due today are shown separately because the calculated balance already includes today's recorded movements; overdue items stay out of the forecast until you update their date. Brújula does not detect bills, reconcile planned items against imports or change recorded transactions. The forecast is only as complete as the items you enter.

If private planning data cannot be read, the outlook is unavailable rather than showing an empty list or calculated amounts as if no commitments existed. The notice explains how to recover the data.

Create or edit an item in its focused dialog. Cancel, Close or Escape returns to the outlook; if you changed the form, Brújula asks before discarding those changes.

For a monthly item, leave **Day of month** empty to reveal a sparkle button proposing the day from **Next date**. Review its explanation and activate it to fill the draft. Changing the date never replaces an entered day. For example, a February date on the 28th does not establish whether the contract calls for the 28th, 29th, 30th or 31st: keep the actual recurring day. The proposal is calculated locally, without AI or external requests, and does not save the item.

The 30/90-day totals also include loan estimates explicitly enabled in [Net worth](Wealth). Do not enter those instalments again as manual planned items. Loan estimates assume constant entered terms; an overdue enabled loan date makes the outlook unavailable until reviewed. Manual reconciliation links a recorded loan event to an existing bank movement without duplicating its cash charge; it does not update the next planned date automatically.

## Read the Overview's time windows

**Summary → Overview** combines a current snapshot with clearly dated activity; it does not apply one historical filter to the whole tab.

- Balances, net worth, composition and open positions show the current state or latest available closes. Recorded dividends are historical information, not an extra amount added to wealth.
- Cash-flow cards show this month through today and compare the same elapsed calendar days of the previous month. The cash charts cover six calendar months; their balance change is **between visible closes**, not a full-period opening-to-ending change.
- If cash data or required exchange rates are missing, the flow is not shown as positive or zero: a notice explains that it is unavailable.
- **Purchase activity** covers six calendar months, including the current month. Its average divides recorded purchases by six; it is neither a full-month forecast nor investment performance.
- **Top spending by label** covers three calendar months. **Observed average** divides recorded net spending by three, including the possibly incomplete current month. Missing records do not prove zero real spending. The dates and explanation also apply to each label's monthly average.
- Investment evolution shows the available closes in its saved historical period. Adjust that period in **Summary → Market**; available history can shorten the interval. This does not change the Overview's cash or spending windows.

**Recent transactions** shows up to five recorded movements dated through today, without a historical start-date filter. Future-dated records remain saved in **Transactions** and appear in a separate notice with their count and earliest date; they do not displace recent movements. If all records are future-dated, the empty state explains that there are no movements dated through today. These records are not the manually planned items in **Cash outlook**.

## Plan month by month

The **Monthly planner** tab shows a 12-month calendar for the year you choose. Each month card shows average spending, average investment and average income, the three labels where most money goes, the expected margin (income − spending − net investment) and a bar comparing its spending with the heaviest month of the year. Months already lived also show what actually happened, how it compares with the average, where most was spent and the largest outflows; future months show the largest outflows of the same month in earlier years. When a list has more than three entries, choose **View list** to review it in a dialog; these selections are not necessarily all the month's movements. Income includes dividends, which are shown separately. If a month has no classified movements, it is estimated from unclassified cash inflows and outflows and marked with ~; giving your labels an economic class makes the figures exact.

The planner loads when you first open it. If you switch tabs during loading, it resumes when you return. If loading fails, choose **Retry**; switching tabs does not discard an unfinished label filter.

Expand the calculation explanation to read it alongside the planner and its notices.

The summary, calendar, past audit and seasonality use the portfolio currency, with historical references converted at their dates. The **Future** view values nominal commitments using the latest suitable rate as an estimate. No future exchange rate is predicted.

The **seasonal buffer** estimates a monthly reserve by spreading expected excesses over typical spending across twelve months. When data is insufficient, it shows a dash rather than claiming there are no peaks; even an estimate cannot guarantee future spending.

Each month averages the same calendar month in previous years, so seasonal costs are kept. Choose **History used** (12 months, 2 years or 3 years; also 5 or 10 years when the complete available history allows it): three years is recommended because it smooths one-off events without mixing in outdated habits. The 5- and 10-year options stay hidden when complete months are missing. With less history Brújula uses what exists and tells you how many months it used. If a month has no history, the typical month is shown instead. Only complete months with classified transactions count; the current month and the first month of imported data are skipped. Give your labels an economic class in **Preferences → Labels** to get meaningful figures. Averages are estimates, not guarantees or financial advice.

In **Preferences → Labels**, each label can enable **Exclude from the monthly planner**. Transactions carrying that label are omitted from the planner's historical and actual figures. The label and transactions remain available throughout the rest of the app; the exclusion affects only this planner and can be reversed at any time.

For recurring expenses that should appear only once in a summary—for example, a monthly mortgage—enable **One outflow per summary** on the same row. **Estimated recurring outflows** shows each label separately: it sums its payments within each month, calculates the historical average and uses the latest transaction description. The value is marked `≈` to make clear that it is an estimate, not an exact future payment. Other transactions appear separately under **Historical reference outflows**. An actual month shows the complete monthly total. If a month contains several matches for the same label, Brújula shows a review warning for possible duplicate payments or exceptional charges; every transaction remains included in averages and totals.

New labels are repeatable by default. Brújula does not enable this option from the label name because even a mortgage can have an adjustment, correction or exceptional charge that must be retained. Enable **One outflow per summary** explicitly only for concepts you want treated that way in the planner.

Exclusion and one-outflow settings are private to the user and portfolio in this browser. When you rename or merge labels, both options follow the resulting label; during a merge an option is kept if either label had it. Deleting a label removes its options here. Other browsers or devices do not synchronize these preferences, so review them separately. If a label change is interrupted, use **Retry remaining changes**; already saved changes are retained.

**Net cash flow is not personal savings.** It also includes securities purchases/sales, deposits and withdrawals.

Choose **Analysis period** to change account activity, spending by label, personal analysis and the interval shown by the cash-balance chart. By default, activity starts with **Year to date**, unless a previous choice is restored. Its selection is separate from transaction filters; the displayed dates describe the period used by this view. Market comparisons and portfolio-history charts keep their own period controls.

**Year to date** runs from 1 January through today. The 3, 6 and 12-month and 2 and 5-year options include the current calendar month; the exact dates appear beside the selector. You can also choose the complete previous month. From 1–15 January, an optional shortcut offers the last 12 months for more context. This view offers up to five years; use **Transactions** for all history. The period changes the activity shown, not the saved records or today's portfolio balance.

Use **Filter by label** to choose one or more existing labels from the suggestions; you can type comma-separated terms. Use the arrow keys and Enter to choose a suggestion. Each selection appears as a filter you can remove independently. Selecting several labels includes only transactions with all of them, counting each transaction once in totals. To see transactions without labels, choose **Unlabelled**: it replaces the selected labels, and choosing a label turns it off. With no filters selected, all recorded activity in the period is included. Inflows and outflows include transactions before a cash close as well as those after it; each transaction uses its account's gross/net convention at that date.

The filter also chooses which spending-limit cards to show, but does not change their calculations: each limit still includes all spending for its own label, even when transactions do not have the other selected labels.

**Total calculated cash at each month end** always shows the whole portfolio, not a label subtotal. Its scope is stated immediately above the chart: label filters change inflows, outflows and net flow, not the balance line. Each account uses its latest closing balance at that point and subsequent transactions; without a close, its opening balance is an estimated EUR 0. The current month's point runs through the displayed end date, not a future month end.

If a monthly balance is unavailable, the next point does not present a change from an earlier month as a monthly change. If labels fail to load, filtered activity is unavailable, but the whole-portfolio balance remains visible when its own data can be calculated.

The balance summary shows the balance before the interval starts and at its end. **Over period** subtracts those two balances, including the first month's change even for a one-month selection. It does not subtract the first visible month-end close. Earlier history remains part of the starting balance; reconciliations and exchange-rate changes can make the variation differ from net cash flow. If an endpoint or required rate is unavailable, the variation remains unavailable rather than using a later close or assuming zero.

Hover over or keyboard-focus an inflow/outflow bar or balance point to inspect its month and amount in the selected display currency. Balance gaps remain unplotted when a value cannot be calculated.

If labels cannot be loaded, filtered flows and the label breakdown are unavailable rather than shown as zero. Use **Retry in Transactions** to open the label-loading retry. Remove the selected filters to see unfiltered activity while resolving the label error. If cash data cannot be loaded, activity totals and charts remain unavailable; the selected period's dates still apply.

Open **Spending by label** to see where the period's money goes. Its header summarises three figures:

- **Consumption and unclassified outflows**: consumption net of refunds plus outflows that do not have an economic class yet. In EUR, it matches **Recorded consumption** in the personal analysis when every outflow is classified.
- **Other classified outflows**: includes security purchases, transfers, debt repayments and investment taxes. They are not consumption; taxes are still a cost. They are listed separately in a collapsed block.
- **Without economic class**: outflows that cannot be told apart yet and are cautiously counted as spending. Use **Classify labels** to open **Preferences → Labels** and assign them a class.

Classification is the same as in the personal analysis: your exceptions first, then the labels' economic class and finally the transaction type. Each amount uses the transaction's cash, including fees and taxes under its account's gross or net convention. An inflow in a consumption label is treated as a refund and reduces its spending; unclassified inflows are never treated as refunds. A label with no net spending is not shown.

The comparison uses the same calendar span of the previous period, not the same number of days: 1–26 November is compared with 1–26 October, a complete month with the complete previous month, and **Year to date** with the same span last year. **Rising the most** highlights up to three labels with the largest euro increase over that span. Use **Sort by** to show the highest spending first (the default), the largest increase, the most outflows or labels A–Z. The filter at the top also controls this breakdown and the spending-limit cards. Use **Clear labels** to restore all three views.

If more than nine labels have spending, use the arrows below the cards to move between pages. The summary, comparisons and percentages still use the entire filtered period, not just the visible page. Changing the sort order, period or filters returns to the first page.

A transaction with multiple labels appears under each matching label, so do not add label amounts together. Percentages use **Consumption and unclassified outflows**, which counts each transaction once. If economic classes are still loading or cannot be read, Brújula does not guess: it shows every outflow as **Unclassified outflows** and says so in a notice. **View in Transactions** opens the list with that period and label applied; in **Period analysis**, you can sort the breakdown by volume, absolute net flow, transaction count or name.

In the dashboard overview's spending-by-label widget, the arrow percentage compares net spending with the comparable previous period; its tooltip gives the dates and previous amount. The other percentage is the label's share of **Consumption and unclassified outflows**. Bar length compares its amount with the highest-spending label (100%; 4% minimum visual width).

## Correct available cash

See the active portfolio's [estimated cash after each transaction](Portfolios#read-estimated-cash-after-each-transaction) in **Transactions**.

Owners and editors can choose **Edit balance** on the **Available cash** card, enter the actual balance in the currency shown in the dialog and save. If the portfolio combines accounts, first choose the account and enter its balance, not the combined total. An unchanged amount creates no record. **Cancel**, **Close** or Escape discards the unsaved edit.

Saving a changed amount records a close for today, including transactions through today. It keeps that account's existing gross/net amount convention (gross by default), leaves transactions untouched and preserves earlier closes in the cash log. Use **Reconcile cash** for an earlier closing date or to change the convention. If a save cannot be confirmed, reload cash and check the log before retrying.

**Reconcile cash** opens a focused dialog where you enter the statement balance, date and gross/net convention. Review the confirmation before saving; Cancel, Close or Escape asks before discarding a changed form.

## Classify with labels

The economic class belongs to the label, not to each transaction. In **Preferences → Labels**, give each label a class: consumption, income, investment, investment income, own transfer, debt principal or investment tax. Every transaction with that label is then classified the same way, in every portfolio. Cash direction always comes from the transaction itself, so a refund labelled as consumption still reduces spending.

Principal received or repaid is neither income nor consumption. Period debt is the cash inflows less outflows classified this way: **it is not the outstanding balance**. Use this class only when the entire transaction's cash is principal, with no mixed interest or fees. Investment tax is shown as outflows less refunds, separately from purchases and consumption. It does not automatically adjust performance, income or recorded surplus: check its nature and avoid double-counting withholding already included in another transaction. For a payment combining principal and interest, do not treat a single class as a breakdown; retain that limitation until verifiable amounts and a supported breakdown are available.

To use a verifiable breakdown, open **Net worth → Loans and amortization**, record principal, interest and fees in the history, and reconcile that entry with its bank transaction. When the reconciliation remains valid and the breakdown is not estimated, Brújula counts principal as debt and interest and fees as consumption without duplicating the transaction. Individual exceptions take precedence and replace the entire split.

A withdrawal with a loan-linked label that lacks a valid reconciliation or has an estimated breakdown awaits review and is excluded from consumption, spending limits and the planner; it is not assumed to be entirely spending. Check whether it really belongs to the loan: if it has another purpose, change its labels or assign an individual exception. These exclusions can make comparisons and forecasts partial. The planner's margin excludes principal flows and is not available cash.

In **Personal analysis → Exceptions**, choose **All transactions** and search for the payment to see its recorded components. The breakdown is retained without saving anything. Only if the entire transaction needs different treatment, open **Change classification**, explicitly choose its class and save the exception: it replaces the split for the whole transaction. The partial-total notice offers **Go to net worth** to review loans.

Without an economic class, a label is neutral for the personal analysis. Spending limits still count its outgoing payments, because the label already states what the payment was for.

If one transaction has labels with different classes, for example *groceries* (consumption) and *broker* (own transfer), it is in **conflict**: it does not count in the analysis or in any limit until you resolve it. Prefer one class per transaction: keep classes on the labels that describe purpose and leave descriptive labels without a class. When a transaction genuinely needs different treatment, add an exception.

## Read the optional personal analysis

Open **Personal analysis · optional** to see recorded income, consumption and their **recorded surplus** for the selected period.

| Figure | Meaning |
| --- | --- |
| Recorded surplus | Recorded income minus classified consumption. |
| Net investments | Investment purchases minus sales, separate from consumption. |
| Coverage | Classification of available records, not proof that all household accounts were imported. |

The analysis also shows investment income, own transfers and how many transactions in the period have no economic class. Debt and investment tax appear only when transactions of those classes match the selected period and filters. Own transfers do not inflate income or consumption. Missing or ambiguous data produces partial or unavailable figures rather than zeros. Transactions are recorded in EUR; when you change the display currency, historical totals use each transaction date's exchange rate.

## Resolve conflicts with exceptions

**Exceptions** lists label conflicts first, then exceptions. Choose **All transactions** and search by date, description, type, ID or label to classify any transaction, including outside the dashboard period and filters. For each transaction, choose its economic class and cash direction and select **Save exception**; choose **Exclude from the analysis** to leave it out. **Remove exception** restores the inherited exception or label class. Active-portfolio exceptions take priority over inherited exceptions and label classes; they never change transactions or labels.

Results update when you stop typing; press Enter to update them immediately. Searching does not change the other dashboard sections.

The [cash-flow review](Market-and-assistant#how-the-classifications-connect) reuses these exceptions, including source exceptions in linked portfolios, to explain performance-treatment proposals. It does not overwrite your personal analysis or a saved performance treatment. If an exception's cash direction disagrees with the original movement type, it asks for review instead of proposing a treatment.

## Set monthly spending limits by label

1. Create the label in **Preferences → Labels** and assign it to the relevant transactions.
2. Open **Personal finances**. When you already have active spending limits by label, **Spending limits by label** opens by default to show their status; if you have no limits yet, it remains collapsed. You can expand or collapse it at any time, and Brújula remembers your choice during the session.
3. On each current-month card, use the pin in the upper-right corner to fix or release the limit; a filled, highlighted pin means it is fixed. To add a limit, select **New limit**; to change one, select **Edit** on its card. The dialog lets you choose a saved label and enter a positive monthly limit in the portfolio currency. Saving a label that already has a limit replaces its amount. Changes apply to the current month immediately.
   To remove a limit, choose **Remove** on its card and confirm in the application dialog. Cancel to leave it unchanged. In local mode, the label stays excluded from automatic calculations for this portfolio: expand **Excluded from automatic calculations** and select **Allow calculation** to include it again, or save a new limit.
4. Expand **Automatic calculations** to recalculate the current month's plan, including labels hidden by the filter:
   - **Calculate this month's limits** averages each active label's effective limits over the six complete months before the current month. Carried-forward limits count; months without an applicable limit for that label do not. A label with no limit history receives a spending estimate instead. Exclusions are respected.
   - **Estimate this month from spending** sets each label's limit to its average monthly consumption over those six months. Months without spending count as EUR 0, spreading occasional expenses, but only from the month of your first recorded movement; months with partial or unavailable data are excluded. Labels without data keep their limit.

   Results are rounded to cents and replace the current month's limits immediately: every limit that is not fixed is updated, missing labels are added, and fixed limits keep their amount.
5. A filled, highlighted pin keeps a limit unchanged by automatic calculations; select it again to allow later calculations to update the limit. You can still edit a fixed limit's amount manually.

Limits cover only the final month in the selected period, through the displayed end date. Past months are read-only; following months inherit the current plan and fixed states until you change them.

The overview counts the limits visible under the label filter. It separates confirmed overspending, limits within budget, partial spending and unavailable spending. The legend highlights confirmed limits at or above 80%, using the unrounded amount for the warning. Use **Sort by** to put exceeded limits first (the default, ordered by largest overspend), rank by percentage used or sort by label A–Z. Each card shows spending, the limit, the percentage used and how much remains or was exceeded. “Limit from spending” and “Average limit” identify the source and months used to calculate the limit, not the period of the spending shown. Partial spending is not treated as a confirmed outcome. **Unlabelled** has no spending-limit card.

By default, **Hide zero spending** hides cards with confirmed zero spending. Turn it off to see or manage them; your choice is remembered for the session. Partial or unavailable spending remains visible. The card count reflects both filters, while the overview still includes limits for the selected labels, even when their cards are hidden.

Changing this filter, sorting or paging updates only the limits section. If it takes longer, **Updating limits…** appears beside the controls; the previous cards remain visible until the results are ready.

The number of cards per page adapts to the available space, filling rows while more limits remain. The last page may be incomplete.

The filter changes which cards are visible, not the amounts. Limits count consumption and unclassified labelled payments; consumption refunds reduce spending. Investments, transfers, other explicit classes and unclassified incoming money are excluded. Conflicts are excluded until resolved. A payment with several labels can count toward several limits, so do not add the card amounts. Linked portfolios reuse source exceptions unless the linked portfolio has its own; source preferences are never changed.

Label plans are stored with the active portfolio in the browser's local database. JSON backups and encrypted Drive snapshots retain editing, pinning and exclusion decisions, not automatically calculated amounts. Older limits without identified decisions are treated as automatic: they remain in local history but are not included in new backups. Recalculate automatic amounts after restoring. Older Drive copies are unchanged.

JSON backups with these decisions use at least version 15; update every device before sharing them. Earlier JSON backups from version 11 include monthly history, fixed states and average provenance; version 10 has no fixed or average metadata. Version 9 seeds the current month and next month, without inventing earlier history. Earlier JSON versions do not contain label limits. Restoring a version 10 or later JSON backup replaces the months it contains and leaves other saved months unchanged. Renaming or deleting a label updates current and future plans, but leaves past-month history unchanged.

## Protect your preferences

Exceptions are private to your user and portfolio; they are stored in the database and encrypted Drive backups. Portfolio JSON does not contain them: export them separately in **Settings → Data & backups**. Label economic classes are private to your user and shared across your portfolios; they are included in Brújula JSON backups from version 12. Monthly limits by label are portfolio data and are included in supported Brújula backups.

Exact-name rules, category budgets, recurring payments and period comparisons were retired: label classes and spending limits by label replace them. Previous transaction classifications are kept as exceptions.
**Related:** [Portfolio combinations](Portfolios) · [Privacy & backups](Privacy-and-backups)
